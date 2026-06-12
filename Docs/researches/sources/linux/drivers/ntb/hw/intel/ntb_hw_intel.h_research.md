# Research: sources/linux/drivers/ntb/hw/intel/ntb_hw_intel.h

## Purpose
`ntb_hw_intel.h` is the common private header for the Intel NTB driver. It defines supported Intel PCI IDs, common NTB control/link macros, unsafe-access flags, shared register descriptor structs, the central `struct intel_ntb_dev`, and generation-detection helpers.

## Important APIs/Data Structures
The PCI ID list covers Gen1 JSF/SNB/IVT/HSX/BDX primary/secondary/B2B devices, Gen3 SKX B2B, Gen4 ICX B2B, Gen5 GNR B2B, and Gen6 DMR B2B. Link macros parse active, speed, and width bits from cached link status.

`struct intel_ntb_reg` abstracts generation-specific operations and common register layout: link polling, link-is-up test, doorbell read/write functions, NTB control offset, doorbell size, and memory-window BAR mapping. `struct intel_ntb_alt_reg` describes self/peer doorbell, mask, clear, and scratchpad offsets. `struct intel_ntb_xlat_reg` describes BAR translation register families.

`struct intel_ntb_dev` embeds `struct ntb_dev` and stores topology, B2B mapping state, split-BAR state, cached control/link status, resource counts, doorbell masks, IRQ vectors, register descriptor pointers, MMIO mappings, errata/unsafe flags, debugfs nodes, heartbeat work, and Gen4 `dev_up` state.

## Control Flow
The header contributes inline control flow through `pdev_is_gen1()`, `pdev_is_gen3()`, `pdev_is_gen4()`, `pdev_is_gen5()`, and `pdev_is_gen6()`. Common probe uses these helpers to choose Gen1, Gen3, or Gen4 initialization and NTB operation tables.

## Dependencies
It includes Linux NTB, PCI, and non-atomic 64-bit I/O helper headers. It is consumed by all Intel generation C and H files in this work item.

## Integration Points
`ntb_hw_gen1.c` owns the module and probe logic around this shared state. `ntb_hw_gen3.c` and `ntb_hw_gen4.c` provide generation-specific descriptors and callbacks that fill the pointers defined here. NTB clients receive the embedded `struct ntb_dev`; driver code uses `ntb_ndev()` and `hb_ndev()` to recover private state.

## Risks
Adding a PCI ID requires updating both constants and the generation helper or probe will reject it. `intel_ntb_reg` uses a flexible `mw_bar[]`, so each static descriptor must provide enough entries for its `mw_count`. Shared fields such as `db_mask`, `peer_mmio`, and `xlat_reg` have generation-specific semantics; incorrect reuse can break doorbells or translations across generations.

## Test/Build Signals
Successful compilation across all Intel generation files is the main build signal. Runtime signals include correct PCI ID generation dispatch, proper NTB topology assignment, and debugfs reporting of common fields such as memory-window count, doorbell masks, and link status.
