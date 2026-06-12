# Research: sources/linux/arch/powerpc/platforms/chrp/setup.c

## Purpose
Defines the CHRP machine descriptor and most of the platform-wide boot-time policy for machine identification, interrupt discovery, CPU info, progress output, power control, and miscellaneous board quirks. It is the central orchestration file for CHRP bring-up.

## Important APIs/Data Structures
Exports `_chrp_type` and defines helpers such as `chrp_setup_arch()`, `chrp_init_IRQ()`, `chrp_init2()`, `chrp_probe()`, and the final `define_machine(chrp)`. It also owns board-type naming tables, MPIC discovery state, and specific restart or cascade handlers for legacy paths.

## Control Flow
Probe verifies the platform is CHRP-like, sets power-off defaults, and calls core initialization. `chrp_setup_arch()` identifies the machine from the root model string, initializes RTAS and optional RTC hooks, enables Pegasos L2 cache, and selects special restart behavior for briq hardware; later `chrp_init_IRQ()` discovers MPIC and i8259 topology, installs SMP operations when safe, and binds fallback IRQ paths for Pegasos.

## Dependencies
Relies on RTAS, Open Firmware traversal, MPIC and i8259 infrastructure, PCI bridge discovery, NVRAM helpers, and time hooks declared in `chrp.h`. It also uses CHRP-specific constants from `gg2.h` and board-specific data inferred from firmware properties.

## Integration Points
This file is the integration hub for the entire CHRP directory: it calls `chrp_find_bridges()`, `chrp_nvram_init()`, `chrp_time_init()`, and uses `chrp_smp_ops` when MPIC-backed SMP is available. The machine descriptor hooks are what make the generic PowerPC boot path delegate to CHRP code.

## Risks
Because it multiplexes many board families, small changes in model-string handling or IRQ discovery can redirect whole machines into the wrong path. The code also contains several legacy assumptions about firmware layout and optional devices, making missing OF properties a recurring failure mode.

## Test/Build Signals
Healthy builds register the `CHRP` machine descriptor and link all dependent hooks. Runtime signals are correct board-type logging, working RTAS progress/RTC services, discovered PCI host bridges, and a functioning interrupt tree on IBM, Motorola, Pegasos, and briq variants.
