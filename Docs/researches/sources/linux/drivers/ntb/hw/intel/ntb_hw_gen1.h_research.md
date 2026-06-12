# Research: sources/linux/drivers/ntb/hw/intel/ntb_hw_gen1.h

## Purpose
`ntb_hw_gen1.h` defines Intel Gen1 Xeon NTB register offsets, topology bitfields, resource counts, B2B default address constants, hardware errata flags, and prototypes for common helper functions implemented in `ntb_hw_gen1.c` and reused by Gen3/Gen4.

## Important APIs/Data Structures
The header names Gen1 PCI config and BAR0 MMIO offsets for BAR limits, translations, secondary BAR bases, doorbell registers, scratchpads, PPD, link status, and error status. It defines topology masks such as `XEON_PPD_TOPO_B2B_USD`, split-BAR state, memory-window counts, doorbell counts, vector layout, scratchpad count, and B2B address defaults.

Extern data `xeon_b2b_usd_addr` and `xeon_b2b_dsd_addr` provide shared B2B address templates. Function prototypes expose common helpers including `ndev_init_isr()`, `xeon_ppd_topo()`, `ndev_db_addr()`, `ndev_db_read()`, `ndev_db_write()`, memory-window query callbacks, link and doorbell callbacks, scratchpad callbacks, and `xeon_link_is_up()`.

## Control Flow
The header has no runtime flow, but Gen1 initialization uses its constants to read PPD topology, size memory windows, program B2B BARs, and set up interrupt vectors. Later generations include this header to reuse common NTB callbacks and B2B address defaults.

## Dependencies
It includes `ntb_hw_intel.h` for common Intel structures, device IDs, and NTB type declarations. It assumes Linux NTB, PCI, and MMIO types are already available through that common header.

## Integration Points
`ntb_hw_gen1.c` is the direct implementation consumer. `ntb_hw_gen3.c` and `ntb_hw_gen4.c` include this file to call shared helpers and use Xeon constants such as `XEON_MW_COUNT` and the B2B address exports.

## Risks
This header is not purely Gen1-private; it is also the cross-generation helper declaration point. Changing prototypes or shared constants can break Gen3/Gen4. Errata flags drive safety policy and workaround selection; changing their meaning can expose unsafe doorbell or scratchpad paths. BAR offsets and topology masks are hardware contracts.

## Test/Build Signals
Compile-time signals include successful linkage of Gen3/Gen4 calls to Gen1 helper functions. Runtime signals include correct topology derivation, correct debugfs register labels, and successful B2B setup for Gen1 devices.
