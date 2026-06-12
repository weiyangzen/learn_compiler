# Research: sources/linux/arch/m68k/fpsp040/ssin.S

## Purpose
Provides software implementations of `sin`, `cos`, and combined `sincos` for the 68040 FPSP, including separate entry points for denormalized inputs. The code targets extended-precision inputs and emphasizes bounded-error polynomial evaluation after argument reduction.

## Important APIs/Data Structures
- Exported entry points: `ssin`, `scos`, `ssincos`, `ssind`, `scosd`, `ssincosd`.
- Polynomial coefficient tables `SINA*` and `COSB*`.
- Range-reduction constants `TWOBYPI`, `INVTWOPI`, `TWOPI1`, `TWOPI2`, and external `PITBL`.
- Uses `fpsp.h` frame storage plus external helpers `t_extdnrm` and `sto_cos`.

## Control Flow
- Denormal entry points route to `t_extdnrm` or set up the same core flow with adjusted mode bits.
- `SINBGN` / `SINMAIN` handle `sin` and `cos` via a shared path that checks `|X|` against small/large bounds.
- For moderate inputs, the code reduces `X` to `N*(pi/2)+r`, determines the quadrant, and chooses `SINPOLY` or `COSPOLY`.
- `REDUCEX`, `LOOP`, `WORK`, and related labels implement the slower `x rem 2pi` reduction path for large arguments.
- `ssincos` / `SCMAIN` reuse the same reduction logic but compute and store both odd and even polynomials, using `sto_cos` to place the cosine result in the user-selected destination.

## Dependencies
- Includes `fpsp.h`.
- Depends on external `PITBL` data for precomputed multiples of `pi/2`.
- Integrates with common denormal handling and result-storage helpers.

## Integration Points
- Referenced from the FPSP dispatch table in `tbldo.S` for normal, denormal, zero, NaN, and specialized `sincos` cases.
- Returns primary result in `%fp0`; `sincos` also produces `%fp1` and relies on shared result-storage conventions.
- Preserves compatibility with the FPSP exception model by routing tiny and denormal cases through common helpers.

## Risks
- Large-argument reduction is numerically delicate; mistakes in `PITBL` indexing or quotient parity would flip quadrants.
- The file multiplexes multiple public entry points through shared state, so small changes can affect `sin`, `cos`, and `sincos` together.
- Accuracy claims depend on the exact coefficients and reduction constants remaining synchronized.

## Test/Build Signals
- No self-tests are embedded.
- The header documents accuracy, monotonicity, and cycle expectations, which serve as design-level signals.
- Build success depends on the broader `fpsp040` package providing `PITBL`, `t_extdnrm`, and `sto_cos`; runtime validation should cover tiny arguments, `|X| < 15pi`, and very large reductions.
