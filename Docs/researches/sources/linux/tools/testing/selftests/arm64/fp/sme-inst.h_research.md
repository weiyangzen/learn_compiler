# Research: sources/linux/tools/testing/selftests/arm64/fp/sme-inst.h

## Purpose
Assembly include that provides raw encodings and macros for SME/SME2 instructions not necessarily understood by all assemblers.

## Important APIs/Data Structures
Defines `REG_FPMR`, `rdsvl`, `smstop`, `smstart_za`, `smstart_sm`, `_ldr_za`, `_str_za`, `_ldr_zt`, and `_str_zt`. The macros emit `.inst` encodings for RDSVL, ZA row loads/stores, and ZT0 loads/stores.

## Control Flow
No standalone flow. Included assembly files expand the macros at instruction sites.

## Dependencies
Requires the GNU assembler preprocessor style used by `.S` files. The encodings assume arm64 SME architectural instruction definitions.

## Integration Points
Used by FP ptrace, SVE/SME stress, ZA fork, ZA test, ZT test, and RDVL assembly helpers.

## Risks
Incorrect encodings would invalidate multiple tests while still assembling. Because this header is assembly-only, including it from C would fail. Feature gating must remain in the caller.

## Test/Build Signals
Assembler success and runtime pass of SME/SME2 tests are the practical validation signals.
