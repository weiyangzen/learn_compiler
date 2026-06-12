# Research: sources/linux/drivers/crypto/chelsio/chcr_core.h

## Purpose
This header defines the core CHCR device, driver-global, and work-request structures shared between the transport layer and the algorithm layer. It also exposes the top-level interfaces used to send work requests, register algorithms, and handle firmware responses.

## Important APIs/Data Structures
- `struct chcr_driver_data`: global active/inactive device tracking and round-robin device selection state.
- `enum chcr_state`: device lifecycle states `CHCR_INIT`, `CHCR_ATTACH`, and `CHCR_DETACH`.
- `struct chcr_wr`: composite firmware request structure containing the lookaside WR header, ULP packet headers, security CPL, and inline key context.
- `struct chcr_dev`: per-device runtime state including detach work, inflight reference count, and lifecycle state.
- `struct uld_ctx`: wrapper binding `struct chcr_dev` to cxgb4 low-level device information.
- Helper functions/macros: `sgl_len()`, `padap()`, `CHK_PAD_ERR_BIT()`, `CHK_MAC_ERR_BIT()`, `CIP_WR_MIN_LEN`, and `HASH_WR_MIN_LEN`.
- Exported entry points: `assign_chcr_device()`, `chcr_send_wr()`, `start_crypto()`, `stop_crypto()`, `chcr_uld_rx_handler()`, and `chcr_handle_resp()`.

## Control Flow
- The header itself has no runtime flow, but its structures define the key control boundaries.
- `struct chcr_dev.inflight` and detach completion fields are central to the request lifetime coordination implemented in `chcr_core.c`.
- `struct chcr_wr` gives `chcr_algo.c` a fixed memory layout to populate before passing SKBs to `chcr_send_wr()`.
- `sgl_len()` feeds work-request sizing decisions across cipher, hash, and AEAD code.

## Dependencies
- Pulls in Linux crypto API definitions plus Chelsio transport headers `t4_hw.h`, `cxgb4.h`, `t4_msg.h`, and `cxgb4_uld.h`.
- Shared by both `chcr_core.c` and `chcr_algo.c`.
- Uses TLS-related includes because the broader Chelsio driver stack shares transport definitions with TLS offload machinery.

## Integration Points
- Forms the common ABI between CHCR transport management and CHCR algorithm implementations.
- Exposes the transport send path and response callback contract that the algorithm file depends on.
- Encodes work-request minimum sizes that influence immediate payload vs scatter-gather packaging in the algorithm layer.

## Risks
- Structure layout drift would break assumptions in `chcr_algo.c` WR builders and response handlers.
- The inflight state and detach timing values are correctness-critical for safe device removal.
- The sizing macros are easy to misuse because they combine multiple protocol header sizes and are consumed in WR capacity arithmetic.

## Test/Build Signals
- Build signal: successful compilation requires synchronized Chelsio transport headers and Linux crypto types.
- Runtime signal: correctness is reflected indirectly through successful WR formation, response handling, and orderly detach behavior.
- There are no tests here; regressions would manifest as compile issues, malformed WRs, or detach/inflight lifecycle failures.
