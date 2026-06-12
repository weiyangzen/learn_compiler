# Research: sources/linux/arch/m68k/Kconfig

## Purpose
Defines the root architecture configuration for Linux/m68k: common capability selects, high-level memory-management options, and inclusion points for CPU, machine, bus, and device submenus.

## Important APIs/Data Structures
Key symbols include `M68K`, `MMU`, `MMU_MOTOROLA`, `MMU_COLDFIRE`, `MMU_SUN3`, `HZ`, `PGTABLE_LEVELS`, `BOOTINFO_PROC`, and `PM`. The file also sources `Kconfig.cpu`, `Kconfig.machine`, `Kconfig.bus`, and `Kconfig.devices`.

## Control Flow
Kconfig evaluation begins with `M68K` capability selects, then exposes platform setup menus, kernel features, optional non-MMU power management, and device options. Runtime code later consumes the chosen symbols through preprocessor paths and build selection.

## Dependencies
Depends on global kernel Kconfig infrastructure and subordinate m68k Kconfig fragments.

## Integration Points
This file is the root for the entire `arch/m68k` build and directly governs selectors used by the top-level Makefile and `Kbuild`.

## Risks
Architecture-wide `select` usage can create hidden dependencies or force subsystems unexpectedly. A wrong default here has large downstream impact because nearly every m68k file compiles under one of these symbols.

## Test/Build Signals
Validated by `make menuconfig`/`oldconfig` behavior and by resulting build graphs. Important signals for this subset are whether non-MMU 68000, Amiga, Atari, and Apollo choices become reachable.
