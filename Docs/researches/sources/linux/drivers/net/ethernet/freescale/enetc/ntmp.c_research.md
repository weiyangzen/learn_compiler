# Research: sources/linux/drivers/net/ethernet/freescale/enetc/ntmp.c

## Purpose
This file implements a NETC Table Management Protocol 2.0 helper library. ENETC4 uses it to manage hardware tables through a NETC control BD ring, currently covering MAC Address Filter Table entries and RSS table entries.

## Important APIs and Data Structures
- `ntmp_init_cbdr()` / `ntmp_free_cbdr()` initialize and tear down a `struct netc_cbdr`.
- `ntmp_maft_add_entry()`, `ntmp_maft_query_entry()`, and `ntmp_maft_delete_entry()` manage MAFT entries by entry ID.
- `ntmp_rsst_update_entry()` and `ntmp_rsst_query_entry()` manage the 64-entry RSS table.
- `struct ntmp_user` supplies table versions, device, and CBDR rings.
- `struct netc_swcbd` tracks per-descriptor DMA data buffers.
- Internal helpers build NTMP headers, allocate aligned data buffers, lock/select the CBDR, transmit commands, and validate responses.

## Control Flow
CBDR init allocates coherent descriptor memory with extra room for 128-byte alignment, allocates software descriptor tracking with `vcalloc()`, initializes indices from hardware PIR/CIR, writes base address and length registers, and enables the ring.

Command transmission cleans the ring when enough descriptors are in use, copies the command descriptor and software buffer record into the next slot, advances PIR, polls CIR for completion, checks system-bus and NTMP response errors, and copies the writeback descriptor back to the caller.

MAFT add/query/delete and RSST update/query allocate a 32-byte-aligned DMA data buffer, fill common request data and NTMP request headers, serialize command ring access with a mutex, transmit the command, copy response data when needed, and unlock.

## Dependencies
- Uses `linux/fsl/netc_global.h` for register access and NTMP private definitions from `ntmp_private.h`.
- Called from `enetc_cbdr.c` ENETC4 wrappers and `enetc4_pf.c` MAC/RSS code.
- Uses DMA coherent allocation, vmalloc/vfree, mutexes, iopoll, and bitfield helpers.

## Integration Points
- ENETC4 PF initializes `si->ntmp_user` with one ring and table versions before port configuration.
- ENETC4 MAC exact filtering uses MAFT APIs.
- ENETC4 RSS ethtool/get-set paths use RSST APIs through SI ops.

## Risks
- Only one CBDR is currently selected; scaling to multiple rings would require selection logic changes.
- Data buffer ownership is transferred into `cbdr->swcbd[]` and freed during ring cleaning or final teardown; missed cleaning can retain DMA buffers longer than expected.
- Command timeout is short (`1000 us`) and may be tight under slow hardware or heavy contention.
- RSST requires exactly 64 entries; callers must provide that size.
- Query response layout assumptions differ by table and are guarded only by `compare_eid`.

## Test and Build Signals
- Build should include NTMP private headers and ENETC4 callers.
- Runtime tests should cover CBDR init/free, MAFT add/query/delete, RSST update/query, command timeout/error status paths, ring-full cleaning, repeated updates to ensure DMA buffers are freed, and teardown after failed commands.
