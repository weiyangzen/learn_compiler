# Research: sources/linux/arch/m68k/Kconfig.cpu

## Purpose
Defines CPU-family, CPU-model, and processor-specific options for classic m68k, Sun3, and ColdFire builds.

## Important APIs/Data Structures
Major symbols include `M68KCLASSIC`, `COLDFIRE`, `SUN3`, `M68000`, `M68328`, `M68EZ328`, `M68VZ328`, many ColdFire SoC symbols, cache-mode choices, `CLOCK_FREQ`, `RMW_INSNS`, and capability booleans such as `CPU_HAS_NO_CAS`.

## Control Flow
Kconfig first chooses the CPU family, then exposes CPU-model options and processor-specific tuning. Downstream source files use these symbols to select directories, compiler flags, register headers, timer logic, and machine menus.

## Dependencies
Depends on global MMU state and internal capability symbols. It feeds directly into `arch/m68k/Makefile` CPU flag selection and `Kbuild` directory inclusion.

## Integration Points
This file is central to the 68000 subset: `M68000` enables `arch/m68k/68000/`, while `M68328`, `M68EZ328`, and `M68VZ328` choose the DragonBall-specific paths used by `head.S`, `ints.c`, and `timers.c`.

## Risks
The symbol graph is dense and uses many implicit selects. Incorrect capability flags can generate code for instructions or cache behaviors that hardware does not support. Defaults like `M68020` under MMU classic builds also affect compiler flag resolution.

## Test/Build Signals
Validated by correct menu behavior and by resulting compiler flags in `arch/m68k/Makefile`. Successful per-CPU builds and hardware boot are the practical runtime signals.
