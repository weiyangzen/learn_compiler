# Research: sources/linux/arch/microblaze/kernel/setup.c

## Purpose
Coordinates high-level MicroBlaze architecture setup after the earliest assembly boot phase, including memory, OF tree expansion, CPU description, cache initialization, PCI bring-up, early machine init, and time setup.

## Important APIs/Data Structures
Defines per-CPU entry bookkeeping variables (`KSP`, `KM`, `ENTRY_SP`, `R11_SAVE`, `CURRENT_SAVE`), the `.data` `cmd_line` buffer, `setup_arch()`, `machine_early_init()`, `time_init()`, and optional debugfs initialization helpers.

## Control Flow
`setup_arch()` wires up the command line pointer, sets memory limits, expands the flattened device tree, initializes CPU info, initializes caches, and invokes PCI setup. `machine_early_init()` handles ROMFS relocation out of BSS for uClinux, clears BSS, performs early DT initialization, records pinned-TLB usage into `kernel_tlb`, reports ramdisk/FDT location, validates MSR-instruction support assumptions, copies interrupt vectors into low memory, and seeds initial per-CPU mode/current values. `time_init()` initializes clocks, fills CPU frequency, and probes timers.

## Dependencies
Depends on section symbols, OF/FDT, cache management, timer probe infrastructure, CPU info setup, and PCI initialization.

## Integration Points
This file is the main C-side architecture bring-up path reached after `head.S`. It feeds later MMU init, timer registration, and proc/debug interfaces.

## Risks
Several operations are one-shot and destructive: BSS clearing, vector copying, ROMFS relocation, and early DT setup. The code also warns about kernel/CPU MSR-instruction mismatches, which can indicate a broken build/bitstream pairing.

## Test/Build Signals
Boot logs include ramdisk/FDT location, ROMFS relocation details, and MSR-support mismatch warnings. Optional debugfs nodes expose MicroBlaze-specific debug state.
