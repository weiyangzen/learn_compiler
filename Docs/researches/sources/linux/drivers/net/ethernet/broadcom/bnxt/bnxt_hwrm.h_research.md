# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_hwrm.h

## Purpose
`bnxt_hwrm.h` defines the public HWRM request-management contract for the bnxt driver. It describes managed request contexts, wait tokens, mailbox selection helpers, timeout constants, DMA layout constants, and prototypes for request lifecycle operations.

## Important APIs/Data Structures
- `enum bnxt_hwrm_ctx_flags` defines internal ownership/dirty-response bits and public request flags such as silent error handling and full timeout waiting.
- `struct bnxt_hwrm_ctx` tracks one managed request's DMA memory, response, optional DMA slice, size, flags, timeout, allocation watermark, and GFP flags.
- `enum bnxt_hwrm_wait_state`, `enum bnxt_hwrm_chnl`, and `struct bnxt_hwrm_wait_token` model mailbox response waiting.
- DMA layout constants define one two-page request object with request, response, and context offsets, alignment, sentinel, and short-command limits.
- Inline helpers `hwrm_total_timeout`, `bnxt_cfa_hwrm_message`, `bnxt_kong_hwrm_message`, and `bnxt_hwrm_func_cfg_short_req_init` encapsulate common policy.
- `hwrm_req_init` is a typed macro over `__hwrm_req_init`.

## Control Flow
- Header inline control flow is limited to timeout calculation, switch-based CFA command classification, KONG routing decisions, and short `HWRM_FUNC_CFG` request sizing.
- The declared API establishes the request lifecycle: init, optional hold/customize/slice, send or send silent, then automatic consumption or explicit drop.

## Dependencies
- Depends on firmware HSI definitions from `linux/bnxt/hsi.h`.
- Uses Linux bit, DMA, RCU, hlist, GFP, and endian-related types through including sources.
- Assumes the main bnxt structure supplies HWRM size/timeouts and firmware capability bits.

## Integration Points
- Included by all bnxt modules that send firmware commands.
- KONG routing logic affects CFA/flow commands and explicit KONG target IDs before `bnxt_hwrm.c` writes mailbox registers.
- The short `FUNC_CFG` initializer lets older devices with 128-byte request limits issue truncated configuration requests safely.

## Risks
- Public and internal context flags share one enum; new public flags must update `HWRM_API_FLAGS` to preserve copy/replace semantics.
- The hard-coded DMA layout must remain consistent with `bnxt_hwrm.c`; changing offsets can corrupt response or context memory.
- CFA command classification must be updated when firmware adds new KONG-routed CFA requests.
- Timeout constants tune both performance and reliability; too-short values cause false failures, while too-long values can stall driver operations.

## Test/Build Signals
- Build validation catches prototype drift and HSI command-name availability.
- Runtime validation comes from broad HWRM command coverage, especially long requests, short-command requests, KONG CFA commands, ring-completion commands, and held-response callers.
