# Research: sources/linux/drivers/net/wireless/ath/ath6kl/htc-ops.h

## Purpose

`htc-ops.h` is the inline dispatch layer for Host Target Communications operations. It lets the rest of ath6kl call HTC lifecycle, service connection, TX/RX buffer, credit, and completion operations without caring whether the active implementation is mailbox-based or pipe-based.

## Important APIs and Data Structures

The wrappers dispatch through `struct ath6kl_htc_ops`, stored at `ar->htc_ops` and accessed through `target->dev->ar` for target-scoped calls. Covered operations include create, wait target, start, connect service, transmit, stop, cleanup, flush TX endpoint, flush RX buffers, activity changes, RX buffer count, add RX buffers, credit setup, and pipe-style TX/RX completion callbacks.

## Control Flow

Core initialization selects an HTC implementation by calling either `ath6kl_htc_mbox_attach()` or `ath6kl_htc_pipe_attach()`, which installs `ar->htc_ops`. Later code calls wrappers such as `ath6kl_htc_create()`, `ath6kl_htc_wait_target()`, `ath6kl_htc_conn_service()`, and `ath6kl_htc_tx()`. The wrapper forwards directly to the implementation. Pipe HIF callbacks call `ath6kl_htc_tx_complete()` and `ath6kl_htc_rx_complete()` to enter the selected HTC implementation.

## Dependencies

The header includes `htc.h` and `debug.h`. It depends on `struct htc_target`, `struct htc_packet`, service connection structs, endpoint IDs, and the operation table defined in `htc.h`.

## Integration Points

Core driver initialization and teardown use lifecycle wrappers. WMI/data code uses service connection, TX, RX-buffer, and flush wrappers. HIF USB/pipe code can deliver skb completions through the `tx_complete` and `rx_complete` entries. Mailbox HIF interrupt handling enters HTC through functions declared in `htc.h` rather than this wrapper for the RX pending path.

## Risks

The wrappers perform no null checks. `target->dev->ar->htc_ops` must be valid and complete before any wrapper is called. Because mailbox and pipe implementations do not implement identical behavior internally, users of the generic wrappers must rely only on the common contract in `htc.h`. Completion wrappers are meaningful for pipe transport and must not be called unless the selected implementation supplies those entries.

## Test and Build Signals

Build signals include both HTC implementations populating all operation-table members referenced by wrappers. Runtime signals include successful create/wait/start/connect/TX/stop/cleanup sequences for mailbox and pipe transports, correct service endpoint assignment, and clean flushing with pending TX/RX buffers.
