# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_hwrm.c

## Purpose
`bnge_hwrm.c` implements the core HWRM command transport used by the BNGE driver to communicate with firmware. It allocates DMA-backed request/response buffers, validates request handles with a sentinel, sends requests through the BAR0 firmware mailbox, waits for polling or completion-based responses, maps firmware error codes to Linux errno values, and manages HWRM command resources.

## Important APIs/Data Structures
- `bnge_hwrm_req_create()` allocates a DMA pool buffer, places `struct bnge_hwrm_ctx` near the end, initializes common `struct input` fields, and returns a typed request pointer.
- `bnge_hwrm_req_send()` and `bnge_hwrm_req_send_silent()` send requests and normally free the context unless the response has been held.
- `bnge_hwrm_req_hold()` marks the context as internally owned and returns the response area so callers can inspect firmware output after send.
- `bnge_hwrm_req_drop()` releases a held request and any auxiliary DMA slice.
- `bnge_hwrm_req_replace()`, `bnge_hwrm_req_timeout()`, `bnge_hwrm_req_flags()`, `bnge_hwrm_req_alloc_flags()`, and `bnge_hwrm_req_dma_slice()` customize a request before send.
- `struct bnge_hwrm_wait_token` tracks sequence ID, target channel, and wait state for completion-driven or deferred commands.

## Control Flow
Request creation allocates a 2-page DMA pool buffer, writes the common HWRM input fields, and records metadata in the embedded context. Sending validates the sentinel, creates a wait token under `bd->hwrm_cmd_lock`, assigns a sequence ID, writes the request to BAR0 with `__iowrite32_copy()`, zeros the remaining request window, rings the firmware doorbell, and waits for either completion state or response length plus final valid byte. After a response arrives, the valid byte is cleared for compatibility, firmware error code is translated, and the context is either marked dirty for held-response reuse or invalidated and returned to the DMA pool.

## Dependencies
- Depends on `bnge.h` for `struct bnge_dev`, device state, BAR mappings, firmware caps, and locks.
- Depends on `bnge_hwrm.h` for context structures, timeout constants, DMA layout, flags, and exported prototypes.
- Uses Linux DMA pool/coherent allocation, PCI/MMIO accessors, RCU hlist helpers, mutexes, delays, and endian helpers.
- Expects HSI `struct input`, `struct output`, HWRM request type IDs, response error codes, and completion ring constants from `<linux/bnge/hsi.h>`.

## Integration Points
- All higher-level firmware helpers in `bnge_hwrm_lib.c`, link configuration, ring allocation, VNIC setup, resource reservation, and context backing-store setup route through this transport.
- Completion path code outside this file must update `bnge_hwrm_wait_token.state` for completion-ring commands; this file also handles direct polling when no completion ring is used.
- `bnge_init_hwrm_resources()` must run before any HWRM request; `bnge_cleanup_hwrm_resources()` cancels pending tokens and destroys the DMA pool during teardown.
- `bnge_hwrm_req_dma_slice()` supports HWRM commands needing additional coherent memory beyond the inline request/response buffer.

## Risks
- Request lifetime is manual: callers that hold a response must call `bnge_hwrm_req_drop()`, while non-held requests are freed automatically by send.
- Sentinel validation catches many invalid request pointers, but misuse after free can still become memory corruption if the buffer is recycled and sentinel coincidentally matches.
- Timeout math and polling loops are latency-sensitive; too-short waits can fail slow firmware operations, while too-long waits can stall netdev operations.
- Completion versus polling depends on `cmpl_ring`; mismatched constants or completion processing bugs can deadlock commands until timeout.
- `bnge_hwrm_req_replace()` can point `ctx->req` at caller-owned memory for non-short commands; callers must ensure that memory remains valid through send.

## Test/Build Signals
- Build signals include successful compilation of every HWRM helper using `bnge_hwrm_req_init()` and the typed HSI request structs.
- Probe-time signals include successful `HWRM_VER_GET`, function capability queries, driver registration, and resource query commands.
- Runtime signals include firmware command timeout logs, out-of-sequence response warnings, `FW returned busy`, or mapped errno failures during open/close/link changes.
- Stress tests should exercise repeated open/close, firmware reset paths, held responses, oversized/extended requests, and silent error paths.
