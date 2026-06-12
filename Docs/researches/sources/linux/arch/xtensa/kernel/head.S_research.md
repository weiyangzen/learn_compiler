# Research: sources/linux/arch/xtensa/kernel/head.S

## Purpose
- Implements the earliest Xtensa kernel boot path: reset entry, MMU/cache setup, relocation of boot data, BSS clearing, bootstrap and secondary CPU stack setup, and CPU restart entry for hotplug.

## Important APIs/Data Structures
- Exported entry points `_start`, `_startup`, and optional `cpu_restart`.
- Data symbols `start_info` and `swapper_pg_dir`.

## Control Flow
- `_start` preserves boot parameters in `excsave1`, sets up window/debug state, optionally initializes the MMU, and jumps into `_startup`.
- `_startup` clears debug/timer/coprocessor state, initializes caches and vector base, sets the bootstrap stack from `start_info`, relocates boot data, clears BSS, flushes or invalidates caches as needed, and finally calls `init_arch` and `start_kernel`.
- On SMP secondary cores branch through `.Lboot_secondary`, wait for startup cycle-count handoff, and call `secondary_start_kernel`; `cpu_restart` reinitializes enough hardware state for a hotplugged CPU to re-enter `_startup`.

## Dependencies
- Depends on MMU and cache helper macros, MX register access, linker symbols for relocation tables and BSS boundaries, and optional SMP globals such as `cpu_start_ccount` and `cpu_start_id`.

## Integration Points
- Forms the assembly entry from the bootloader or reset vector into generic Xtensa C boot code and seeds later secondary CPU startup.

## Risks
- This code runs before most diagnostics exist; mistakes in relocation, cache setup, or stack initialization usually yield silent hangs.
- The `start_info` and `swapper_pg_dir` symbols are shared with later boot and SMP code, so layout or section mistakes have wide impact.

## Test/Build Signals
- Build signal is successful linking of boot sections and page-aligned `swapper_pg_dir`.
- Runtime signals are a booting kernel, correct secondary startup, and successful CPU restart after hotplug.
