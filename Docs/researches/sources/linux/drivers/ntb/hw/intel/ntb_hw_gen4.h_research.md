# Research: sources/linux/drivers/ntb/hw/intel/ntb_hw_gen4.h

## Purpose
`ntb_hw_gen4.h` defines Intel Gen4 and later NTB register offsets, topology masks, resource counts, control bits, LTR values, errata-related revision helpers, and public prototypes used by the Gen4 implementation and common Intel probe code.

## Important APIs/Data Structures
The header defines ICX revision bounds, PCI config offsets, BAR0 MMIO offsets for translation, interrupt, scratchpad, doorbell, link, PPD, LTR, and Gen6 PPD0 location. It defines topology masks for ICX and SPR-style devices, link-control bits, slot status clear bits, doorbell/vector/scratchpad counts, NTB control snoop bits, sideband jump control, and LTR active/idle encoding.

Public prototypes include `ndev_ntb4_debugfs_read()`, `gen4_init_dev()`, and `intel_ntb4_ops`. Inline helpers `pdev_is_ICX()` and `pdev_is_SPR()` classify Gen4 devices by revision range.

## Control Flow
The header itself only executes inline revision checks. Gen4 C code uses its constants to decode topology, set errata flags, initialize BAR translations, configure interrupt vectors, clear link-status interrupts, control link disable/training, program LTR, and report debugfs state.

## Dependencies
It includes `ntb_hw_intel.h` for common PCI device generation helpers and `struct intel_ntb_dev`. It assumes the common Intel driver handles PCI ID matching before these revision helpers are used.

## Integration Points
`ntb_hw_gen4.c` is the direct implementation consumer. `ntb_hw_gen1.c` includes this header to route probe and debugfs reads for Gen4, Gen5, and Gen6 devices.

## Risks
Revision-based ICX/SPR classification controls topology decoding and errata selection. Future Gen4 revisions could fall into `pdev_is_SPR()` even if they require distinct handling. Several register offsets are MMIO rather than PCI config space, unlike older generations, so using older access patterns would be incorrect. LTR constants affect link power/performance behavior.

## Test/Build Signals
Compile-time signals are successful Gen4 object linkage and no duplicate or missing prototype errors. Runtime signals include correct device classification, valid PPD topology, successful link training through the PPD0 offset, and coherent Gen4 debugfs register output.
