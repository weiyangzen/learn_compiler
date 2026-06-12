# Research: sources/linux/drivers/net/wireless/ath/ath6kl/hif.c

## Purpose

`hif.c` implements common HIF support for mailbox-style ath6kl transports: scatter bounce-buffer copying, async read/write completion dispatch, firmware crash dump retrieval, mailbox polling, RX interrupt enable control, scatter submission, interrupt bottom-half processing, interrupt mask/unmask, and HIF setup.

## Important APIs and Data Structures

Public APIs are `ath6kl_hif_rw_comp_handler()`, `ath6kl_hif_poll_mboxmsg_rx()`, `ath6kl_hif_rx_control()`, `ath6kl_hif_submit_scat_req()`, `ath6kl_hif_intr_bh_handler()`, `ath6kl_hif_disable_intrs()`, `ath6kl_hif_unmask_intrs()`, `ath6kl_hif_mask_intrs()`, and `ath6kl_hif_setup()`. The file uses `struct ath6kl_device` for interrupt register shadows, `struct hif_scatter_req` for bundled transfers, and `struct htc_packet` for async completion context.

## Control Flow

Setup initializes the device lock, copies mailbox block size from `ar->mbox_info`, validates it is a power of two, computes `block_mask`, and disables interrupts. Normal interrupt processing enters `ath6kl_hif_intr_bh_handler()`, which loops until done or timeout and calls `proc_pending_irqs()`. That function reads the target interrupt register table, extracts valid host interrupt bits, handles mailbox lookahead by calling `ath6kl_htc_rxmsg_pending_handler()`, and dispatches CPU, error, and counter interrupts to helper handlers.

Firmware crash handling is triggered by the target debug counter interrupt. It clears the counter, reads the firmware register-dump pointer through diagnostic access, dumps register values, reads firmware logs, and notifies recovery with `ATH6KL_FW_ASSERT`. Scatter submission configures mailbox address/request flags for read or write, copies virtual scatter data into a bounce buffer when needed, calls the HIF scatter operation, and copies read data back for synchronous virtual scatter.

## Dependencies

The file depends on `hif.h`, `core.h`, `target.h`, `hif-ops.h`, `debug.h`, and `trace.h`. It uses HIF register addresses and bitfield macros from target/common headers, HTC mailbox constants from `htc.h`, target address translation macros, diagnostic helpers declared in `core.h`, and recovery/logging APIs.

## Integration Points

HTC mailbox RX uses `ath6kl_hif_poll_mboxmsg_rx()` for startup control messages and `ath6kl_hif_intr_bh_handler()` for runtime interrupt draining. HTC mailbox TX/RX bundling uses `ath6kl_hif_submit_scat_req()`. Core recovery receives firmware assert notifications from HIF debug interrupt handling. Bus-specific HIF implementations provide the low-level `read_write_sync`, `write_async`, IRQ, and scatter operations called through `hif-ops.h`.

## Risks

Interrupt register shadow state is protected by `dev->lock`, and misuse can desynchronize host shadows from device registers. `proc_pending_irqs()` assumes a schedulable bottom-half context because it performs synchronous I/O. Mailbox polling can time out and only opportunistically checks for firmware assert status. Scatter write completion for async operations depends on lower-layer completion callbacks, while read scatter is synchronous and immediately touches the request. A non-power-of-two block size fails setup. Firmware crash dump reads rely on valid host-interest addresses and target address translation.

## Test and Build Signals

Runtime signals include successful HIF setup, disabled interrupts after setup, clean interrupt unmask/mask transitions, mailbox lookahead delivery to HTC, RX blocking/unblocking through `ath6kl_hif_rx_control()`, scatter read/write success, and crash dump output on firmware assert. Negative tests should cover timeout polling, invalid block sizes, HIF read/write failures, no RX buffers, and debug counter interrupts.
