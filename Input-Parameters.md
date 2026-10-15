This code uses QuantumEspresso style inputs. Below are description of inputs, and examples <br />
- A section is denoted by &, and comments are # <br />
- Inputs are not case sensitive <br />
- Inputs with multiple numbers are delimited by space <br />
- The code won't check for input titles that are incorrect, so please be careful! <br />

## &CONTROL Section

- **SO = 10.0 0.01 0.01**
  - **Spin orbit coupling (eV)** <br />
    *No defaults* <br />
   Specifies the strength of spin-orbit coupling in electron volts (eV). <br />
   First number is for ligand 2p, second number is for transition metal 3d <br />
   third number is for core-hole state in 3d orbital, if not specified it will be set to the second value.
  
- **SC1 = 1.0 0 0.1**
  - **F<sub>0,1,2</sub> for l = 1**  <br />
  - **or F<sup>0,1,2</sup> for l = 1 (if input values are larger than 1)**<br />
    *No defaults* <br />
  A set of Slater integrals for Ligand 2p orbitals. The first value represents \(F<sub>0</sub>\), the third value are \(F<sub>2</sub>\).  <br /> Same applies to `SC2` and `SC2EX` <br />
  Usually F<sub>odd_number</sub> is not allowed. <br />
  See [M. Haverkort's thesis](https://arxiv.org/pdf/cond-mat/0505214) for calculated slater integrals using Hartree-Fock method.

- **SC2 = 4.5 0 0.189453 0 0.013078**
  - **F<sub>0,1,2,3,4</sub> for l = 2**    <br />
  - **or F<sup>0,1,2,3,4</sup> for l = 2 (if input values are larger than 1)** <br />
    *No defaults* <br />
  A set of Slater integrals for transition metal 2p orbitals, representing \(F<sub>0</sub>\), \(F<sub>2</sub>\), and \(F<sub>4</sub>\) values. 

- **SC2EX = 4.5 0 0.202367 0 0.013981**
  - **F<sub>0,1,2,3,4</sub> for l = 2**  
  - **or F<sup>0,1,2,3,4</sup> for l = 2 (if input values are larger than 1)** <br />
    *No defaults* <br />
  Similar to `SC2`, but this set of parameters represents the exchange Slater integrals for \(l = 2\) in the core-hole state.

- **FG = 4.5 4.315 5.807 2.454**
  - **F<sup>0</sup>,G<sup>1</sup>,F<sup>2</sup>,G<sup>3</sup>**  
    *No defaults* <br />
  Represents a set of values for the \(F\) integrals used core-hole valence-hole Coulomb interaction.

- **HFscale = 1.0**
  - **Hartree-Fock scaling factor**  
    *default = 1.0* <br />
  Defines the scaling factor for the `SC2` and `SC2EX`.

- **CF = 0 0 1.2 1.2 1.2**
  - **Crystal field splitting parameters**  
    *No defaults* <br />
  Defines the crystal field parameters *in hole language* <br />
  In order: d<sub>x<sup>2</sup>_y<sup>2</sup></sub>, d<sub>z<sup>2</sup></sub>, d<sub>xy</sub>, d<sub>xz</sub>, d<sub>yz</sub>

- **tpd = 0.6**
  - **Hopping parameter between transition metal and ligand (eV)**  
    *No defaults* <br />
  Represents the hopping parameter \(t<sub>pd</sub>\) between a transition metal and its ligand in electron volts.

- **tpp = 0**
  - **Hopping parameter between ligands (eV)**  
    *No defaults* <br />
  The hopping parameter \(t<sub>pp</sub>\) between ligands, defined in electron volts.

- **MLCT = 3.5**
  - **Metal-to-ligand charge transfer energy (eV)**  
    *No defaults* <br />
  Specifies the energy related to metal-to-ligand charge transfer. <br />
  If `EFFDEL = False`, then the raw value is inserted in the Hamiltonian
  If `EFFDEL = True`, then the code will calculate the value in the Hamiltonian, where `EFFDEL` = E(d<sup>n</sup>) - E(d<sup>n-1</sup>L)

- **EFFDEL = True**
  - **Use effective delta or not**  
    *default = True* <br />
    See `MLCT`

- **tpdzr = 1**
  - **Hybridization strength between d<sub>z<sup>2</sup></sub> and p<sub>xx</sub>, p<sub>yy</sub> orbitals**  
    *default = 0.25* <br />
  This value should be set to 0.25 of `tpd` <sup>[1](https://books.google.com/books?hl=en&lr=&id=4jQOBwFFq2cC&oi=fnd&pg=PP1&dq=electronic+structure+harrison&ots=SmCuGMaBzh&sig=D9Apiguh6NdiNHQuwhgk46XHlBw#v=onepage&q=electronic%20structure%20harrison&f=false)</sup> if there is apical oxygen <br />
  If no apical oxygen, then 1 might be better (Unless you are modeling cuprates, for example). <br />
  See `&CELL`, `Coordination` <br />
  [1]: Harrison, W. A. (2012). Electronic structure and the properties of solids. Ch. 19

- **sigpi = 0.5**
  - **Bonding strength ration between sigma and pi bonds**  
    *defaults = 0.5* <br />
   Modifies the value of `tpp` depends on the bond.

- **MF = 0.11**
  - **Molecular (exchange) field on the valence d spin (eV)**  
    *default = 0* <br />
  A mean-field stand-in for superexchange with neighbouring magnetic sites, applied as -`MF`*S<sub>z</sub> on the transition metal d shell only. <br />
  It splits the M<sub>s</sub> sublevels by `MF` per unit M<sub>s</sub>, which turns the &Delta;M<sub>s</sub> = 1, 2 spin-flip transitions (enabled by spin-orbit coupling and core-valence exchange) into resolvable inelastic peaks instead of leaving them degenerate with the elastic line. <br />
  Diagonal in S<sub>z</sub>, so it does not break the block structure.

- **TPPPI = 0.05**
  - **Ligand-ligand &pi; bonding, square planar (eV)**  
    *default = 0* <br />
  Enters the inter-ligand hopping as (`tpp` - `TPPPI`), the Slater-Koster -(V<sub>&sigma;</sub> - V<sub>&pi;</sub>) combination. <br />
  The default of 0 reproduces the previous `tpp`-only form exactly.

- **DIAG = 4**
  - **Diagonalization method selector**  
    *defaults = 2* <br />
    - `diag = 1`: DGEES
    - `diag = 2`: DSYEV, default if matrix size <= 2000
    - `diag = 3`: DSYEVR
    - `diag = 4`: ARPACK, default if matrix size >= 100000, requires `EXNEV` and `GSNEV`

- **GSNEV = 10**
  - **Ground state eigenvalues**  
  Only matters if `diag = 4`

- **EXNEV = 10**
  - **Excited state (Core-hole) eigenvalues**  
  Only matters if `diag = 4` <br />
  In the case for `diag = 4` and `solver = 4`, users can set EXNEV <= 0 to skip diagonalization of core-hole state

- **OVERWRITE = True**
  - **Overwrite photon file**  
    *default = False* <br />
  If set to `True`, allows overwriting of existing photon files in the directory.

---

## &CELL Section

- **Coordination = "Square Planar"**
  - **Coordination geometry, string closed by quotation marks**  
    *default = ""* <br />
  Defines the coordination geometry of the atomic sites, if empty then no ligand is chosen <br />
  User can define their own cluster at cluster.hpp and hilbert.cpp::assign_cluster <br />
  Also see `HYBMAT` for custom hybridization matrix <br />
    - `coordination = "" or "none" or "ion"`: Only transition metal
    - `coordination = "square planar" or "sqpl"`: one oxygen per x & y direction
    - `coordination = "octahedral" or "oct"`: one oxygen in x & y & z direction

- **Sites = 1**
  - **Number of atomic sites**  
    *default = 1* <br />
  Anything beyond 1 is not yet tested.

- **Holes = 3**
  - **Number of holes**  
    *default = none* <br />
  Defines the number of holes in the system.

- **HYBMAT = ""**
  - **Custom hybridization matrix, input with filepath**  
    *default = ""* <br />
  See tmat-example.txt for example and how to use.
---

## &PHOTON Section

- **XAS = true**
  - **X-ray absorption spectrum flag**  
    *default = false* <br />
  If set to `true`, computes the X-ray absorption spectrum (XAS).

- **RIXS = true**
  - **Resonant inelastic X-ray scattering flag**  
    *default = false* <br />
  If set to `true`, computes the resonant inelastic X-ray scattering (RIXS) spectrum.

- **pvin = 1 1 1**
  - **Polarization vector for incident photons**  
    *default = 0 0 0* <br />
  Defines the polarization vector for incident photons. 
- **pvout = 1 1 1**
  - **Polarization vector for outgoing photons**  
    *default = 0 0 0* <br />
  Defines the polarization vector for outgoing photons.

- **epsloss = 0.1**
  - **Broadening in the loss energy direction (eV)**  
    *default = 0.1* <br />
  Specifies the energy loss in the RIXS spectrum in electron volts.

- **epsab = 0.1**
  - **Broadening in the absorption energy direction (eV)**  
    *default = 0.1* <br />
  Specifies the energy absorption width in electron volts.

- **solver = 4**
  - **Solver method**  
    *default = 1* <br />
    - `solver = 1`: Evaluate matrix element exactly, output *exact* peaks in XAS & RIXS
    - `solver = 2`: Evaluate Kramers-Heisenberg Normally, outputs a matrix nedos * nedos
    - `solver = 3`: Do both 1 and 2
    - `solver = 4`: Iterative method. XAS will use Continued Fraction Expansion (CFE). RIXS uses BiCGStab + CFE
   4 is highly recommended for (fake) parallelization over incident energies and polarizations for large problems

- **niterCFE = 100**
  - **Number of iterations in Continued Fraction Expansion**  
    *default = 150* <br />
   Specify the number if `solver = 4`, see [this publication](https://link.aps.org/doi/10.1103/PhysRevLett.59.2999) for the algorithm

- **CGTOL = 1e-10**
  - **Residual convergence parameter for BiCGStab**  
    *default = 1e-8* <br />
   Specify the number if `solver = 4` and RIXS is enabled. <br />
   **Important:** This is specifically the **squared norm** of the residual vector <br />
   *TODO: Jacobi preconditioner doesn't seem to work well here, any other options..?* <br />

- **precond = 0**
  - **Preconditioners for conjugate gradient algorithm**  
    *default = 0* <br />
    - `precond = 0`: No preconditioner will be used
    - `precond = 1`: Supply the solved vector from previous incident energy as initial guess. This can be used for very dense RIXS calculations, but not well benchmarked/tested.

- **Edge = L**
  - **Absorption edge**  
    *default = None* <br />
  Specifies the absorption edge to be used in the XAS or RIXS calculations. <br />
    - `edge = L`: performs absorption on transition metal *L* edge
    - `edge = K`: performs absorption on all ligand *K* edge

- **NEDOS = 2000**
  - **Number of energy bins**  
    *default = 1000* <br />
  Defines the number of bins for either the XAS or RIXS calculation, depending on `solver` selection

- **AB = -25 25**
  - **Energy range (eV)**  
    *default = -20 20* <br />
  2 values, Specifies the absorption energy range for XAS.

- **ABMAX = 30**
  - **energy range for absorption energy**  
    *default = -1* <br />
  Sets absorption energy range, starting from the lowest excitation energy  <br />
  overrides the `AB` value. If `abmax = -1` then this option is disabled

- **INCIDENT = -1 1 2**
  - **Incident energy for RIXS**  
    *default = 0 0 0* <br />
  This is specifically for `solver = 4` <br />
    -If the 3<sup>rd</sup> value >= 0, then the <u>inputs</u> are: E<sub>min</sub>, E<sub>max</sub>, number of points <br />
    -If the 3<sup>rd</sup> value = -1, then the code will automatically determine the starting point of the incident energy to the first excitation. <u>Inputs</u>: energy range, number of points, -1
- **EM = 8**
  - **Maximum energy loss (eV)**  
    *default = 15* <br />
  Sets the maximum energy loss in electron volts RIXS calculation.

- **EMLO = -2.5**
  - **Minimum energy loss (eV)**  
    *default = -2* <br />
  Lower bound of the energy-loss axis, the counterpart of `EM`. <br />
  Negative values are energy **gain** (anti-Stokes): the system gives energy to the photon, which can only happen from an excited initial state, for example after a pump. Widen this to see those features.

- **CROSS = FALSE**
  - **Cross polarization for RIXS** <br />
    *default = false* <br />
  Enables or disable cross polarization for RIXS calculation
## &PUMP Section

Time-resolved (pump-probe) calculations. The pump is an optical field that enters through a
Peierls substitution on the **hybridization only** &mdash; the hopping phase picks up
**k** &rarr; **k** + **A**(t), with

```
A(t) = PUMPAMPX * exp(-(t - PUMPT0)^2 / (2 * PUMPSIGMA^2)) * sin(PUMPFREQ * (t - PUMPT0))
```

All times in this section are natural units with &hbar; = 1, i.e. eV<sup>-1</sup>
(1 eV<sup>-1</sup> = 0.658 fs). <br />
Every key below defaults to zero or false, so an input without a `&PUMP` section behaves
exactly as a static calculation. <br />
See `example/tr_NiO` for worked inputs.

- **TIMEDEP = true**
  - **Master switch for the real-time machinery**  
    *default = false* <br />
  Must be `true` for anything else in this section to take effect.

- **TDOCCSCAN = true**
  - **Orbital hole occupations versus time**  
    *default = false* <br />
  Propagates the ground state through the pulse and writes the hole occupation of each orbital against time, over the window set by `TDTMIN`/`TDTMAX`. <br />
  The cheapest way to check whether a pump setting does anything at all before committing to a spectrum.

- **TRXAS = true**
  - **Time-resolved XAS flag**  
    *default = false* <br />
  One absorption spectrum per delay in `TRDELAY`. The core-hole Hamiltonian is frozen at each probe sample, which is valid while `TAUCH` is short compared with `PUMPSIGMA`.

- **TRRIXS = true**
  - **Time-resolved RIXS, frozen-Hamiltonian snapshot (Mode A)**  
    *default = false* <br />
  Reuses the equilibrium `solver = 4` machinery with a pump-snapshotted core-hole Hamiltonian and the propagated ground state at each probe sample. <br />
  Cheaper than `TRRIXS2`, but the intermediate state does not evolve and the loss axis uses the static ground-state Hamiltonian.

- **TRRIXS2 = true**
  - **Time-resolved RIXS, two-time correlator (Mode B)**  
    *default = false* <br />
  The full two-time correlator of [PRB **99**, 104306](https://doi.org/10.1103/PhysRevB.99.104306), propagating genuinely inside the core-hole sector. <br />
  Note that it writes one file set **per degenerate ground state** (`trRIXS2_chan<n>_*`); a single channel is not the cross section, the observable is their sum. Use `util/sum_trrixs2_channels.py`. <br />
  It also needs a complete eigenbasis for the final-state resolution of identity, so `GSNEV` and `EXNEV` must cover the whole block; the code warns if they do not.

- **PUMPFREQ = 0.25**
  - **Pump angular frequency (eV)**  
    *default = 0* <br />
  This is &omega; directly, **not** a number of cycles: `PUMPFREQ = 3.14159` means &omega; = &pi; eV.

- **PUMPAMPX = 5.0**
  - **Pump amplitude along x, dimensionless**  
    *default = 0* <br />
  The amplitude of the Peierls **phase**, in radians &mdash; not a field. The phase is (e*d/&hbar;)*A<sub>phys</sub> with d the transition metal&ndash;ligand bond length. <br />
  Use `util/pump_units.py` to convert an amplitude into a peak electric field and a fluence, and `util/PUMP_UNITS.md` for the derivation. <br />
  Note that the peak phase is **not** `PUMPAMPX`: when &omega;*&sigma; is small the sine and the Gaussian barely overlap, and the peak is roughly `PUMPAMPX`*&omega;*&sigma;*e<sup>-1/2</sup>.

- **PUMPAMPY = 0**
  - **Pump amplitude along y, dimensionless**  
    *default = 0* <br />
  As `PUMPAMPX`, for the y bond direction.

- **PUMPAMPZ = 0**
  - **Pump amplitude along z, dimensionless**  
    *default = 0* <br />
  As `PUMPAMPX`, for the z bond direction. Octahedral coordination only.

- **PUMPSIGMA = 1.2247**
  - **Gaussian envelope width of the pump (eV<sup>-1</sup>)**  
    *default = 0* <br />
  The pulse spans roughly `PUMPT0` &plusmn; 3*`PUMPSIGMA`. <br />
  Check &omega;*&sigma; before trusting a setting: `PUMPFREQ`*`PUMPSIGMA` well below 1 means the envelope is a fraction of an optical cycle, which is a convenient numerical kick rather than a realizable pulse.

- **PUMPT0 = 0**
  - **Centre of the pump pulse (eV<sup>-1</sup>)**  
    *default = 0* <br />
  Delays in `TRDELAY` are measured on the same axis, so `PUMPT0 = 0` makes them delays relative to the pump.

- **TDDT = 0.02**
  - **Time step of the real-time propagator (eV<sup>-1</sup>)**  
    *default = 0.02* <br />
  Step for the Lanczos propagator of exp(-iH&middot;dt). Also the default probe sampling step, see `TRDTPROBE`.

- **TDM = 12**
  - **Krylov subspace dimension per propagator step**  
    *default = 12* <br />
  Larger values let the propagator take the same step more accurately.

- **TDTMIN = -40**
  - **Start of the time window for `TDOCCSCAN` (eV<sup>-1</sup>)**  
    *default = -5* <br />
  Only used by the occupation scan; the spectroscopies set their own window from `TRDELAY` and `TRPROBESIGMA`.

- **TDTMAX = 120**
  - **End of the time window for `TDOCCSCAN` (eV<sup>-1</sup>)**  
    *default = 15* <br />
  See `TDTMIN`.

- **TAUCH = 2.5**
  - **Core-hole lifetime (eV<sup>-1</sup>)**  
    *default = 0.5* <br />
  A **physical** lifetime, entering as &Gamma;<sub>ch</sub> = 1/`TAUCH`. It is deliberately independent of `epsab` and `epsloss`, which are numerical broadenings. <br />
  Do not set it to 1/`epsab`: that reintroduces a real-time sweep of thousands of steps per probe sample, which is exactly what this separate parameter exists to avoid.

- **TRPROBESIGMA = 3.0**
  - **Probe pulse width (eV<sup>-1</sup>)**  
    *default = 1.0* <br />
  In `TRRIXS2` this, and **not** `epsloss`, sets the energy resolution of the loss axis: the width is the Fourier transform of the probe envelope, FWHM &asymp; 2.25/`TRPROBESIGMA`. <br />
  Resolving 100 meV features therefore needs `TRPROBESIGMA` &asymp; 20, which is expensive; the simulated window grows with it.

- **TRDTPROBE = 0.05**
  - **Probe sampling step (eV<sup>-1</sup>)**  
    *default = `TDDT`* <br />
  Step at which the probe envelope samples the trajectory. Values &le; 0 fall back to `TDDT`.

- **TRDELAY = -5.0 20.0 2**
  - **Pump-probe delays: start, end, number of points**  
    *default = 0 0 0* <br />
  Mirrors the format of `INCIDENT`. A count of 1 gives the single delay at `start`. <br />
  **Include a delay that precedes the pulse.** Every time-resolved path starts its trajectory from the static ground state at t<sub>lo</sub> = min(`TRDELAY`) - 4*`TRPROBESIGMA` and propagates forward. If t<sub>lo</sub> falls after the pulse the pump is never applied, and the result is silently the equilibrium one for every delay and every amplitude. The code warns when it detects this, but the fix is to keep an early delay in the list.
