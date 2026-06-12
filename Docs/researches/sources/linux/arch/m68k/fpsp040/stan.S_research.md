# Research: sources/linux/arch/m68k/fpsp040/stan.S

## Purpose
Implements tangent for the 68040 FPSP with polynomial/rational approximation on a reduced argument and fallback reduction for large inputs. A separate `stand` entry handles denormal inputs through shared logic.

## Important APIs/Data Structures
- Exported entry points: `stan`, `stand`.
- Rational approximation coefficients `TANP*` and `TANQ*`.
- Range-reduction tables/constants: `INVTWOPI`, `TWOPI1`, `TWOPI2`, `TWOBYPI`, and public `PITBL`.
- External helper `t_extdnrm`.

## Control Flow
- `stand` branches to shared denormal handling.
- `stan` checks whether the input falls in the fast interval `2^-40 < |x| < 15pi`.
- `TANMAIN` reduces the argument to `N*(pi/2)+r`, determines whether the quadrant requires `tan(r)` or `-cot(r)`, and then evaluates the rational form in `TANCONT` / `NODD`.
- `TANBORS`, `TANSM`, and `REDUCEX` handle tiny inputs directly or perform full `x rem 2pi` reduction for large arguments.
- `RESTORE` finishes by restoring saved state and returning the result in `%fp0`.

## Dependencies
- Includes `fpsp.h`.
- Uses shared table-driven reduction data and the broader FPSP frame conventions.
- Depends on external denormal handling and dispatch infrastructure.

## Integration Points
- Referenced by `tbldo.S` for the `ftan` family.
- Shares the same `PITBL` contract used by other trigonometric kernels, so reduction behavior must match `ssin.S`.
- Returns through normal FPSP library calling conventions, not exception-handler exits.

## Risks
- Quadrant selection errors change tangent into cotangent or flip signs catastrophically.
- Argument reduction for very large inputs is the highest-risk numerical path.
- The file duplicates some trig infrastructure found elsewhere; inconsistencies with `ssin.S` tables or reduction rules would be hard to diagnose.

## Test/Build Signals
- No self-tests are embedded.
- Accuracy and cycle-count targets are documented in comments.
- Build validation comes from successful assembly plus linkage with the shared trigonometric table/export set; runtime validation should stress near `pi/2`, tiny inputs, and large reduction cases.
