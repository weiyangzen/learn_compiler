# Research: sources/linux/tools/testing/selftests/arm64/fp/rdvl.S

## Purpose
Provides assembly implementations for reading the current SVE and SME vector lengths in bytes.

## Important APIs/Data Structures
Exports `rdvl_sve` and `rdvl_sme`. `rdvl_sve` uses the architectural `rdvl x0, #1`; `rdvl_sme` uses the `rdsvl` macro from `sme-inst.h`.

## Control Flow
Each function consists of one vector-length read instruction followed by `ret`.

## Dependencies
Depends on `sme-inst.h` for the `rdsvl` encoding. It must be assembled for arm64 with SVE/SME instruction support or accepted encoded instructions.

## Integration Points
Linked into `rdvl-sve`, `rdvl-sme`, and `vec-syscfg.c` to provide both in-process and exec-child vector-length observations.

## Risks
Executing the wrong function without hardware/kernel support can trap. The helpers do not mask flags returned by `prctl()`; they report the architectural vector length directly.

## Test/Build Signals
Build success confirms assembler acceptance. Runtime is validated by `sve-probe-vls.c` and `vec-syscfg.c` comparisons.
