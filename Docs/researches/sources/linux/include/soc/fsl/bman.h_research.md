# Research: sources/linux/include/soc/fsl/bman.h

## Purpose
Declares the Freescale/NXP DPAA Buffer Manager public buffer and pool API. It lets drivers create buffer pool objects, release buffers to hardware pools, acquire buffers, and query BMan/portal probe state.

## Important APIs/Data Structures
`struct bm_buffer` wraps a 48-bit DMA address and 8-bit BPID in a big-endian 64-bit hardware format. Inline helpers get/set the buffer address and BPID. Public APIs include `bman_new_pool()`, `bman_free_pool()`, `bman_get_bpid()`, `bman_release()`, `bman_acquire()`, `bman_is_probed()`, and `bman_portals_probed()`. `BM_POOL_MAX` sets the architectural pool limit to 64.

## Control Flow
Drivers allocate or receive a pool object, populate `bm_buffer` entries with DMA addresses and BPIDs, release batches of one to eight buffers through a portal ring, and acquire buffers through management commands. Probe-state helpers let dependent drivers defer until BMan and CPU-bound portals are ready.

## Dependencies
Relies on Linux DMA address types and endian conversion helpers for `__be*`, `be64_to_cpu`, `cpu_to_be*`, `upper_32_bits`, and `lower_32_bits`. The actual portal implementation is external to the header.

## Integration Points
Used by DPAA networking and accelerator drivers that share hardware buffer pools with QMan/FMan/CAAM components. The buffer format is compatible with BMan hardware pool entries.

## Risks
Only 48 address bits are preserved; addresses outside that range cannot be represented. Batch size and portal availability must be respected, and `bman_acquire()` leaves buffer contents undefined on starvation or hardware error. Endian conversion mistakes corrupt BPID/address fields.

## Test/Build Signals
Build signals include DPAA drivers compiling against BMan. Runtime signals include BMan probe completion, portal readiness, successful release/acquire cycles, stable BPID assignment, and timeout handling from `bman_release()`.
