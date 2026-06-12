# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/csi_rx_rmgr.c

## Purpose
This file implements CSI RX backend LUT allocation and stream registration state for the input system.

## Important APIs/data structures
The static `isys_csi_rx_rsrc[N_CSI_RX_BACKEND_ID]` array tracks active LUT entries. Public functions initialize/uninitialize it, acquire/release LUT entries, and register/unregister ISYS streams in `sh_css_sp_pipeline_io_status`.

## Control flow
LUT acquire validates backend/packet type, chooses the long or short packet capacity, scans for a clear bit, sets it, fills the entry, and increments counters. Release validates the entry and clears the bit/counters. Stream registration sets an active bit in pipeline IO status and resets `running[port]`; unregister clears the bit.

## Dependencies
It depends on bit operations, ISYS constants, `ia_css_pipeline_get_pipe_io_status()`, and SP pipeline IO status structures.

## Integration points
`virtual_isys.c` acquires LUT entries when creating CSI input ports and metadata ports. Stream registration coordinates CSI RX startup readiness with pipeline IO status.

## Risks
The release assertion for packet type uses `||`-style logic in source, which is weaker than intended range validation. Shared static state has no locking, so concurrent stream creation/destruction would need external serialization.

## Test/build signals
Tests should verify exhaustion for each backend and packet type, duplicate stream registration rejection, unregistering inactive streams, and counter restoration after release.
