# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/csi_rx_rmgr.h

## Purpose
This private header defines the CSI RX backend LUT resource accounting structure used by the ISYS CSI RX resource manager.

## Important APIs/data structures
`isys_csi_rx_rsrc_t` contains `active_table`, `num_active`, `num_long_packets`, and `num_short_packets`. The active table is a bitset for allocated LUT entries within one CSI RX backend.

## Control flow
The structure is initialized to zero, then acquire/release logic sets or clears bits and adjusts packet counters by packet type.

## Dependencies
It depends on `u32` and `u16` type aliases being available from including translation units.

## Integration points
`csi_rx_rmgr.c` owns the static array of this structure, one per backend. `virtual_isys.c` indirectly uses it when creating CSI input ports and metadata channels.

## Risks
The single `active_table` tracks both long and short packet entries; correctness depends on packet-type-specific max counts and non-overlapping interpretation in acquire/release.

## Test/build signals
Resource-manager tests should acquire/release long and short packet entries until exhaustion and confirm counters and active bits return to zero.
