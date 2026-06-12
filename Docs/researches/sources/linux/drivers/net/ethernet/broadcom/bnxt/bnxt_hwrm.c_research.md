# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_hwrm.c

## Purpose

`bnxt_hwrm.c` implements the managed HWRM request layer for the `bnxt` driver. It allocates coherent request/response buffers, validates request objects with sentinels, handles request ownership, provides indirect DMA slices, serializes mailbox access with sequence tokens, writes requests into CHIMP or KONG firmware mailboxes, waits for responses or completion interrupts, maps firmware errors to Linux errno values, and releases resources.

## Important APIs/Data Structures

- `hwrm_calc_sentinel()` and `__hwrm_ctx()` validate that a request pointer belongs to a managed HWRM context and matches its request type.
- `__hwrm_req_init()` allocates one DMA-pool buffer, places request, response, and `struct bnxt_hwrm_ctx` at fixed offsets, initializes common HWRM fields, and returns the typed request pointer.
- `hwrm_req_timeout()`, `hwrm_req_alloc_flags()`, `hwrm_req_flags()`, and `hwrm_req_replace()` customize timeout, DMA slice allocation flags, API-visible context flags, and request content.
- `hwrm_req_hold()` transfers ownership to the caller and returns the response pointer; `hwrm_req_drop()` releases held or aborted requests.
- `__hwrm_to_stderr()` maps HWRM error codes to Linux errno.
- `__hwrm_acquire_token()`, `__hwrm_release_token()`, and `hwrm_update_token()` manage command sequence ids and completion state.
- `__hwrm_send()` is the core mailbox send/wait path.
- `hwrm_req_send()` and `hwrm_req_send_silent()` are the public send APIs.
- `hwrm_req_dma_slice()` allocates request-lifetime coherent memory either from unused space in the request buffer or from a separate DMA allocation.

## Control Flow

The normal caller flow is allocate, fill fields, optionally hold response or allocate DMA slices, then send. `__hwrm_send()` first clears dirty responses for reused held requests, rejects most commands when firmware access is down, validates maximum length, selects KONG for supported CFA/KONG-target commands, acquires a token and sequence id, optionally converts the command to a short-input indirection request, writes the message to BAR0 mailbox registers, clears unused mailbox bytes, and rings the doorbell.

If a completion ring is requested, it waits for the token state to reach complete. Otherwise it polls response length and sequence id, rejects out-of-sequence responses, then waits for the response valid byte. Both paths check firmware fatal/reset state and optional firmware health status during longer waits. On success it clears the valid byte, converts firmware error code to errno, and logs according to silent/full flags. Exit releases the token and either marks a held response dirty or frees the context.

## Dependencies

The file depends on Linux DMA pool/coherent APIs, PCI BAR MMIO, endian helpers, RCU/hlist, mutexes, timing/sleep primitives, netdevice logging, and generated HWRM structures/constants from `linux/bnxt/hsi.h`. It uses driver fields in `struct bnxt`: DMA pool, BAR0 mapping, firmware capability flags, command locks/sequences, pending list, firmware health state, timeout limits, PCI device, and netdevice.

## Integration Points

This is the common firmware transport for every listed subsystem: ethtool link/NVM/stats/self-test, hwmon temperature queries, PTP configuration and timestamp queries, and package flashing. Completion handlers elsewhere call `hwrm_update_token()` when firmware completion interrupts arrive.

## Risks

Ownership is subtle: unheld requests are consumed by send, held requests must be dropped manually, and `hwrm_req_replace()` can point the context at caller-owned memory whose lifetime must exceed the request. The sentinel detects misuse but only at runtime. Mailbox timeout tuning must balance short commands, long NVM operations, firmware reset, and health aborts. The response valid byte is modified for compatibility, so response structures must tolerate that byte being cleared. Only one external DMA slice is supported per request.

## Test/Build Signals

Build signals are broad because most driver firmware commands use this file. Runtime signals include successful `HWRM_VER_GET`, link configuration, NVM access, PTP, and hwmon commands; correct handling of firmware busy/access-denied/unsupported errors; no sentinel mismatch or double-free logs; KONG mailbox routing for CFA commands; valid timeout behavior during firmware reset; and DMA leak checks under held-response and slice-heavy commands.
