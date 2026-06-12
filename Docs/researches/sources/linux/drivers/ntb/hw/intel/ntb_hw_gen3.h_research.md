# Research: sources/linux/drivers/ntb/hw/intel/ntb_hw_gen3.h

## Purpose
`ntb_hw_gen3.h` defines the Intel Skylake Xeon Gen3 NTB register map, resource counts, inline doorbell MMIO helpers, and externally visible Gen3 functions/operation table.

## Important APIs/Data Structures
The header defines PCI config offsets for IMBAR/EMBAR sizes and error status, BAR0 MMIO offsets for NTB control, incoming and outgoing translation windows, interrupt status/mask, scratchpads, doorbells, secondary PCI command, and secondary BAR bases. It defines Gen3 doorbell count, link bit, MSI-X vector count/shift, total shift, and scratchpad count.

Inline helpers `gen3_db_ioread()` and `gen3_db_iowrite()` perform 64-bit doorbell register access. Prototypes expose `ndev_ntb3_debugfs_read()`, `gen3_init_dev()`, Gen3 link enable, doorbell read/clear, peer doorbell set/address, and `intel_ntb3_ops`.

## Control Flow
The header does not execute code except inline doorbell read/write helpers. The implementation uses these constants during Gen3 probe, link polling, interrupt vector setup, B2B setup, memory-window translation, and debugfs dumps.

## Dependencies
It includes `ntb_hw_intel.h` for `struct intel_ntb_dev`, NTB types, and MMIO definitions. Gen3 C code also relies on common Gen1 helper declarations from `ntb_hw_gen1.h`, but this header itself keeps the Gen3 contract narrow.

## Integration Points
`ntb_hw_gen3.c` is the primary consumer. `ntb_hw_gen1.c` includes this header to dispatch to Gen3 initialization and debugfs reporting and to select `intel_ntb3_ops`.

## Risks
Doorbell access is 64-bit, but `db_size` in the Gen3 descriptor is set to `sizeof(u32)` in the C file because peer doorbell addressing is per-bit. Offset mistakes can break interrupt clearing or translation setup. Vector constants must match the interrupt-vector remapping logic.

## Test/Build Signals
Compile-time signals are successful use of Gen3 prototypes across object files. Runtime signals include correct debugfs register labels, link-status updates, and doorbell events matching the Gen3 vector layout.
