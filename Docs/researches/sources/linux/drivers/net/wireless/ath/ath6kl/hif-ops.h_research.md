# Research: sources/linux/drivers/net/wireless/ath/ath6kl/hif-ops.h

## Purpose

`hif-ops.h` is the inline dispatch layer for host interface operations. It wraps `ar->hif_ops` function pointers with consistent ath6kl names and lightweight HIF debug logging, hiding whether the underlying bus is SDIO, USB, or another implementation.

## Important APIs and Data Structures

The wrappers cover synchronous read/write, asynchronous write, IRQ enable/disable, scatter request allocation/submission helpers, suspend/resume, diagnostic read/write, BMI read/write, power on/off, stop, pipe send/default/map operations, and pipe queue-resource queries. The critical data structure is the `struct ath6kl_hif_ops` table defined in `hif.h`, stored at `struct ath6kl::hif_ops`.

## Control Flow

Upper layers call wrappers such as `hif_read_write_sync()`, `hif_write_async()`, `ath6kl_hif_scat_req_rw()`, or `ath6kl_hif_pipe_send()`. Each wrapper logs the operation when relevant and immediately dispatches to the selected bus implementation. The wrapper does not validate pointer availability or bus state, so setup must install a complete operation table before use.

## Dependencies

The header includes `hif.h` for operation table declarations and `debug.h` for `ath6kl_dbg()`. Pipe-specific wrappers depend on skbuff types via HIF declarations. Suspend uses `struct cfg80211_wowlan`.

## Integration Points

Mailbox HTC code uses read/write, scatter, IRQ, and diagnostic wrappers. Pipe HTC code uses pipe send/default/map/free-queue wrappers. BMI and firmware initialization paths use BMI and diagnostic wrappers. Power management paths use suspend, resume, power, and stop wrappers.

## Risks

All wrappers dereference `ar->hif_ops` and the corresponding member without null checks. A partially initialized operation table will fail immediately. Some wrappers use identical or generic debug text, such as pipe service mapping logging as “get default,” so logs can be ambiguous. Because these are inline functions, signature drift in `struct ath6kl_hif_ops` affects many translation units.

## Test and Build Signals

Build signals include successful compilation for every HIF provider with a complete `ath6kl_hif_ops` table. Runtime signals include successful BMI transfers during boot, diagnostic reads/writes, IRQ masking/unmasking for mailbox transport, USB pipe service mapping for pipe transport, and clean suspend/resume/power transitions.
