# Research: sources/linux/tools/testing/selftests/arm64/fp/rdvl.h

## Purpose
Small C header exposing vector-length assembly helpers to C test programs.

## Important APIs/Data Structures
Declares `int rdvl_sme(void);` and `int rdvl_sve(void);`. It contains only an include guard and function prototypes.

## Control Flow
No runtime control flow.

## Dependencies
Depends on linked definitions from `rdvl.S`.

## Integration Points
Included by `rdvl-sme.c`, `rdvl-sve.c`, `sve-probe-vls.c`, and `vec-syscfg.c`.

## Risks
The prototypes expose no feature-detection contract, so callers must guard execution based on HWCAPs or expected test environment.

## Test/Build Signals
Compile/link failures reveal missing `rdvl.S`; runtime correctness is checked by the consumers.
