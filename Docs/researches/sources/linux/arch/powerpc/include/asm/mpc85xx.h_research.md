# Research: sources/linux/arch/powerpc/include/asm/mpc85xx.h

## Purpose
Collects SVR decoding macros and a large table of MPC85xx/P-series/T-series SoC version constants. It is used to identify exact Freescale/NXP parts and revisions from the system-version register.

## Important APIs/Data Structures
Important APIs are the macros `SVR_REV(svr)`, `SVR_MAJ(svr)`, `SVR_MIN(svr)`, and `SVR_SOC_VER(svr)`. The rest of the file is a constant catalog such as `SVR_8548`, `SVR_P2040`, `SVR_T4240`, and `SVR_Unknown`.

## Control Flow
There is no runtime logic beyond macro expansion. Consumers read the hardware SVR value, apply the decoding macros, and compare against the listed constants to select platform quirks or feature sets.

## Dependencies
Dependencies are minimal because the file is just constants. The meaningful dependency is on code elsewhere reading the SVR register and interpreting it consistently.

## Integration Points
Integration points include SoC detection, errata workarounds, platform setup, and driver quirks that need to match exact MPC85xx-family parts.

## Risks
Risk is mainly data accuracy. A wrong constant or stale SOC-version mask will misclassify hardware, and those bugs may only surface on a single affected chip stepping.

## Test/Build Signals
Build signals are compile coverage in all codepaths that match on SVR values. Runtime validation should compare decoded values against known hardware IDs across representative MPC85xx/P/T family boards.
