# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_hwrm.h

## Purpose
`bnge_hwrm.h` declares the BNGE HWRM transport contract: command context metadata, wait-token state, channel identifiers, timeout constants, DMA buffer layout, and the request-management API. It is the shared interface between generic firmware command transport in `bnge_hwrm.c` and higher-level command builders in the rest of the driver.

## Important APIs/Data Structures
- `enum bnge_hwrm_ctx_flags` defines internal ownership, dirty response tracking, silent error mode, and full-wait API flags.
- `struct bnge_hwrm_ctx` stores the sentinel, request/response DMA addresses, optional DMA slice, request length, timeout, allocation cursor, and GFP flags.
- `enum bnge_hwrm_wait_state` and `struct bnge_hwrm_wait_token` define pending/deferred/complete/cancelled command states and sequence tracking.
- `bnge_hwrm_req_init()` is the typed convenience macro over `bnge_hwrm_req_create()`.
- Exported functions manage request creation, hold/drop, flags, timeout, send, silent send, DMA slices, request replacement, and HWRM resource init/cleanup.
- DMA layout macros define a 2-page command buffer with request at the start, response in the final page, and context just before the response page.

## Control Flow
This header does not execute logic beyond the inline `bnge_hwrm_timeout()` helper, which converts wait-loop counts to approximate elapsed timeout units. Its constants shape runtime flow in `bnge_hwrm.c`: buffer-size validation, response location, sentinel placement, short/standard polling cadence, and maximum command timeouts.

## Dependencies
- Includes `<linux/bnge/hsi.h>` for HWRM `struct input`, `struct output`, and HSI request/response definitions.
- Requires Linux DMA, RCU, hlist, endian, and basic integer types through includers.
- Expects `struct bnge_dev` from `bnge.h` in implementations and callers.

## Integration Points
- Every `bnge_hwrm_lib.c` command starts by calling `bnge_hwrm_req_init()` with an HWRM request type.
- Link, netdev, resource, and memory code depend on this API for firmware operations such as PHY config, VNIC allocation, ring allocation, stats contexts, resource reservation, and backing-store configuration.
- Completion handling code uses `struct bnge_hwrm_wait_token` state to wake command waiters for completion-ring based HWRM commands.
- The DMA layout constants must remain compatible with `dma_pool_create()` sizing in `bnge_init_hwrm_resources()`.

## Risks
- `BNGE_HWRM_REQ_MAX_SIZE`, `BNGE_HWRM_DMA_SIZE`, `BNGE_HWRM_RESP_OFFSET`, and `BNGE_HWRM_CTX_OFFSET` are layout-critical; changes can break request validation or overlap request, context, and response memory.
- Timeout defaults are shared by all HWRM users, so aggressive tuning can regress firmware compatibility.
- API flags are masked by `BNGE_HWRM_API_FLAGS`; adding new externally settable flags requires updating that mask.
- The inline timeout helper is used for diagnostics; if polling cadence changes without updating it, timeout logs become misleading.

## Test/Build Signals
- Compile checks should catch mismatched HSI struct names and incorrect prototypes.
- Probe exercises the full API surface through version and capability commands.
- Held-response users should be covered by commands that call `bnge_hwrm_req_hold()` and then `bnge_hwrm_req_drop()`.
- Runtime warning signals include sentinel mismatch, null request, command timeout, or response sequencing errors.
