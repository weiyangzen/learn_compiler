# Research: sources/linux/drivers/ntb/hw/intel/ntb_hw_gen3.c

## Purpose
`ntb_hw_gen3.c` implements Intel Skylake Xeon Gen3 NTB support within the shared Intel NTB module. It supplies Gen3 register descriptors, link polling, MSI-X vector remapping, B2B setup, Gen3-specific memory-window translation, Gen3 doorbell semantics, debugfs reporting, and the Gen3 `ntb_dev_ops`.

## Important APIs/Data Structures
`gen3_reg`, `gen3_pri_reg`, `gen3_b2b_reg`, and `gen3_sec_xlat` describe Gen3 register layout for common code. `gen3_init_dev()` is called from the common PCI probe. `intel_ntb3_ops` is the NTB operation table, reusing many common Gen1 helpers but overriding link enable, memory-window translation, doorbell read/clear, and peer doorbell operations.

Important functions include `gen3_poll_link()`, `gen3_init_isr()`, `gen3_setup_b2b_mw()`, `gen3_init_ntb()`, `ndev_ntb3_debugfs_read()`, `intel_ntb3_link_enable()`, `intel_ntb3_mw_set_trans()`, `intel_ntb3_peer_db_addr()`, and `intel_ntb3_peer_db_set()`.

## Control Flow
Common probe detects the SKX B2B PCI ID, sets `ndev->ntb.ops = &intel_ntb3_ops`, initializes PCI, and calls `gen3_init_dev()`. Gen3 initialization installs `gen3_reg`, reads the Xeon PPD register to derive B2B USD/DSD topology, marks the MSI-X vector 32 erratum, initializes NTB resources, and initializes interrupts.

`gen3_init_isr()` rewrites interrupt vector mapping so interrupt bits align with MSI-X vectors, with a workaround moving the link bit when vector 32 is bad. Link polling clears the link interrupt through the Gen3 interrupt-status register and reads link status from PCI config space. Doorbell peer writes are per-bit 32-bit writes, so `intel_ntb3_peer_db_set()` iterates set bits rather than writing one packed mask.

Memory-window translation uses incoming IMBAR base/limit registers and also updates corresponding endpoint-side EMBAR limits. It requires address alignment to BAR size and verifies both translation and limit writes by reading them back.

## Dependencies
This file depends on `ntb_hw_intel.h` for common state and device helpers, `ntb_hw_gen1.h` for shared callbacks, topology decoding, and B2B address defaults, and `ntb_hw_gen3.h` for Gen3 register offsets. It uses PCI config reads, MMIO accessors, debugfs, and NTB core callbacks.

## Integration Points
`ntb_hw_gen1.c` calls `gen3_init_dev()` and debugfs dispatch calls `ndev_ntb3_debugfs_read()`. The common Intel Makefile links this file into `ntb_hw_intel.o`. NTB clients consume `intel_ntb3_ops` through the NTB core after registration.

## Risks
Gen3 supports only B2B topologies in this implementation; non-B2B PPD values fail probe. The vector-remapping workaround consumes or masks link-related doorbell bits, reducing valid doorbell mask when the erratum is active. Peer doorbells use one MMIO location per bit, so packed doorbell assumptions from other generations would be wrong. Translation setup depends on BAR-size alignment and readback verification.

## Test/Build Signals
Build signals include `intel_ntb3_ops`, `gen3_init_dev()`, and `ndev_ntb3_debugfs_read()` resolving into the composite module. Runtime success includes recognized SKX topology, successful interrupt vector remapping, populated Gen3 debugfs output, and working Gen3 doorbell/link events. Failures include `NTB_TOPO_NONE`, invalid translation alignment, MSI-X setup failures, and translation or limit readback mismatches.
