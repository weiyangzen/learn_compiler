# Research: sources/linux/arch/arm/common/Kconfig

## Purpose
This Kconfig fragment declares common ARM helper symbols used by code in `arch/arm/common`. It exposes enable flags for a small set of platform helpers and support drivers.

## Important APIs/Data Structures
The file defines boolean config symbols `SA1111`, `KRAIT_L2_ACCESSORS`, `SHARP_LOCOMO`, `SHARP_PARAM`, and `SHARP_SCOOP`. `SA1111` additionally `select`s `ZONE_DMA` for SA1100 systems.

## Control Flow
Kconfig evaluates these symbols during configuration, and the resulting values drive object inclusion from the matching `Makefile`. There is no runtime logic, but the selection graph directly controls which C files build.

## Dependencies
Dependencies are intentionally sparse in this fragment, with only `SA1111` expressing a direct selection. Most higher-level constraints likely live in parent Kconfig menus that decide when these options are visible.

## Integration Points
This file integrates configuration policy with `arch/arm/common/Makefile`, which maps the symbols to actual object files. It is the config entry point for the Sharp LoCoMo core and Krait L2 accessor support present in this work item.

## Risks
Minimal local dependencies can make symbols appear in contexts where they are not useful unless parent Kconfig files constrain them correctly. The `select ZONE_DMA` side effect on `SA1111` is also important because selects can widen subsystem impact beyond this directory.

## Test/Build Signals
The basic signal is that enabling or disabling these symbols changes the built objects as expected. Configuration sanity and allmodconfig-style builds help catch missing dependencies or broken selects.
