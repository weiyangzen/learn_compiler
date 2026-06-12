# Research: sources/gcc/libgfortran/intrinsics/trigd.c

## Purpose
Instantiates degree-based trigonometric runtime functions (`SIND`, `COSD`, `TAND`) for every supported real kind and host math-library capability combination.

## Important APIs and Data Structures
- Kind-specific macro blocks for `REAL(4)`, `REAL(8)`, `REAL(10)`, `REAL(16)`, and `REAL(17)`.
- Per-kind constants such as `COSD_SMALL`, `SIND_SMALL`, `COSD30`, and split `pi/180` values.
- Inclusion of `trigd_lib.inc`, which turns the generic algorithm into concrete functions.

## Control Flow
The file does not implement the math directly. Instead, for each enabled real kind it defines precision-specific constants, enables individual functions only when the necessary libm entry points are available, optionally marks infinity support, and includes `trigd_lib.inc`. That include emits the actual `_gfortran_*d_rK` implementations. After each inclusion the macros are undefined so the next kind can be instantiated cleanly.

## Dependencies
- `libgfortran.h` for floating-kind macros and export infrastructure.
- `<math.h>` and a large matrix of `HAVE_*` math-function feature tests.
- `trigd_lib.inc` and, indirectly, `trigd.inc`.

## Integration Points
This file is the build-time specialization layer between libgfortran’s generic degree-reduction algorithm and the host’s available floating-point/math backends. It determines which kind/function combinations exist in the final runtime.

## Risks
- Precision constants and feature gating are highly platform-sensitive; mistakes here can produce numerically wrong results or missing symbols.
- The file contains special handling for `_Float128`, long double, libquadmath, and POWER IEEE128, which increases maintenance complexity.

## Test/Build Signals
Important signals are per-kind symbol emission, unsupported-function failure behavior, and numerical accuracy around exact multiples of 30, 45, 60, 90, and 180 degrees. Cross-platform build coverage matters because most logic is behind feature macros.
