# Research: sources/linux/drivers/edac/altera_edac.h

## Purpose

This header centralizes the register definitions, bit masks, and private driver data structures used by the multi-platform Altera/Intel SoCFPGA EDAC implementation. It is the hardware contract layer that lets `altera_edac.c` support Cyclone V, Arria 10, and Stratix 10 SDRAM and peripheral ECC blocks from one driver family.

## Important APIs/Data Structures

- Register/bitfield macros for multiple hardware generations:
- Cyclone V SDRAM control/status and addressing macros.
- Arria 10 ECC controller, ECC manager, L2, OCRAM, and SDMMC macros.
- Stratix 10 ECC controller, sysmgr, sticky UE registers, and injection block offsets.
- `struct altr_sdram_prv_data`: per-SDRAM-controller register layout description used to abstract Cyclone V versus Arria 10 behavior.
- `struct altr_sdram_mc_data`: runtime state for SDRAM EDAC memory-controller instances.
- `struct edac_device_prv_data`: the generic per-peripheral behavior table, including setup callback, clear masks, injection hooks, alloc/free hooks, IRQ handler, and panic policy.
- `struct altr_edac_device_dev`: runtime state for a discrete ECC-protected device instance.
- `struct altr_arria10_edac`: shared Arria10/Stratix10 ECC manager state, including irq domain, sysmgr regmap, device list, and panic notifier.

## Control Flow

This header does not execute logic, but it shapes the control flow of `altera_edac.c` by:

- providing abstraction tables (`altr_sdram_prv_data`, `edac_device_prv_data`) that let probe paths choose behavior from OF-compatible data rather than hard-coded branches,
- defining the register offsets used by generic interrupt handlers and debugfs injection helpers,
- defining the manager/device split used by Arria10/Stratix10 shared IRQ routing.

## Dependencies

- Consumed by `altera_edac.c`.
- Depends on Linux types, bit macros, IRQ return types, regmap/MMIO consumers, and EDAC core structures indirectly through the C file.
- Assumes the hardware generations keep the documented offsets and semantics stable.

## Integration Points

- The abstraction structures are the main integration surface between OF match tables and runtime behavior.
- The macros encode how the driver talks to:
- SDRAM ECC controller blocks,
- ECC manager sysmgr registers,
- on-chip RAM and L2 blocks,
- Arria10/Stratix10 injection engines,
- panic/reporting paths for fatal DBE handling.

## Risks

- This file is dense with hardware-specific constants. A single bad offset or reused bit mask can corrupt behavior across multiple code paths.
- Similar-looking names across CV/A10/S10 generations increase the chance of mixing the wrong macro into a new path.
- The header carries substantial policy in data-structure shape, especially `edac_device_prv_data`; extending support for new hardware often means understanding several callback conventions correctly.

## Test/Build Signals

- The presence of generation-specific abstraction structures is a strong signal that `altera_edac.c` is table-driven rather than split into separate source files.
- There are no tests here. Validation happens when the corresponding OF match entry selects the right private-data table and the runtime code reads/writes the expected registers.
