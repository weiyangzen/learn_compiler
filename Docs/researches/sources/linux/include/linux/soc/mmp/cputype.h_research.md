# Research: sources/linux/include/linux/soc/mmp/cputype.h

## Purpose
Provides Marvell MMP SoC chip-ID constants and inline predicates for MMP2 and MMP3 variants.

## Important APIs/Data Structures
`mmp_chip_id` is the external SoC ID source. Constants encode MMP2, MMP3, and MMP3 revision IDs. Predicates include `cpu_is_mmp2()`, `cpu_is_mmp3()`, `cpu_is_mmp3_a0()`, and `cpu_is_mmp3_b0()`, with zero-valued stubs when matching machine options are disabled.

## Control Flow
Platform and driver code tests predicates during probe or initialization to select SoC/revision-specific programming or quirks.

## Dependencies
Optionally includes architecture CPU type helpers for ARM/ARM64 and depends on machine config symbols.

## Integration Points
MMP board, clock, pinctrl, and peripheral drivers use these predicates to distinguish silicon variants.

## Risks
`mmp_chip_id` must be initialized before predicates are meaningful. Disabled config stubs can hide runtime-only variant behavior in compile-test builds.

## Test/Build Signals
Build signals include MMP2/MMP3 and disabled configurations. Runtime signals include predicates matching the booted SoC and revision-specific workarounds activating as expected.
