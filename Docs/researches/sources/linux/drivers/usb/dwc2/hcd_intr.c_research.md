# Research: sources/linux/drivers/usb/dwc2/hcd_intr.c

## Purpose

`hcd_intr.c` implements host-mode interrupt handling for the Synopsys DesignWare USB2 OTG controller. It is the runtime state machine that consumes core interrupt status, port events, FIFO events, and per-host-channel interrupt bits, then advances DWC2 queue heads and transfer descriptors through completion, retry, halt, error, and reschedule paths.

The file is host-only logic: it assumes `struct dwc2_hsotg` owns the register window, host channel array, scheduler lists, and queue state created elsewhere. It translates hardware events into Linux HCD-facing URB completion through helpers such as `dwc2_host_complete()`, `dwc2_hcd_qh_deactivate()`, and channel cleanup routines.

## Important APIs and Data Structures

- `irqreturn_t dwc2_handle_hcd_intr(struct dwc2_hsotg *hsotg)` is the top-level host interrupt entry. It checks controller liveness and host mode, reads masked core interrupt status, dispatches SOF, RX FIFO, TX FIFO, port, and host-channel interrupts, and returns `IRQ_HANDLED` only when host work was found.
- `void dwc2_hcd_save_data_toggle(...)` is exported within the DWC2 host code to preserve DATA0/DATA1 state in either the QH for non-control endpoints or the QTD for control data phases.
- `struct dwc2_hsotg` is the central controller state. This file uses `lock`, `frame_number`, `last_frame_num`, `periodic_sched_*` lists, `free_hc_list`, `split_order`, `hc_ptr_array`, `params`, and root-hub status flags.
- `struct dwc2_host_chan` represents the active hardware channel and carries endpoint type, direction, split state, DMA buffer fields, halt status, packet counts, `qh`, and interrupt snapshot fields.
- `struct dwc2_qh` and `struct dwc2_qtd` provide the software schedule and transfer state. Interrupt handlers update QTD control phase, isochronous frame index, split state, retry/error counters, and QH data toggle / ping state.
- Hardware register macros come from `hw.h`, especially `GINTSTS`, `GINTMSK`, `GRXSTSP`, `HPRT0`, `HAINT`, `HCINT(n)`, `HCINTMSK(n)`, `HCTSIZ(n)`, `HCCHAR(n)`, `HCSPLT(n)`, and bitfields such as `HCINTMSK_XFERCOMPL`, `HCINTMSK_CHHLTD`, `HCINTMSK_NAK`, and `TSIZ_*`.

## Control Flow

`dwc2_handle_hcd_intr()` is called by the common interrupt layer with the controller lock held internally. In host mode it reads `dwc2_read_core_intr()` and dispatches individual bits. SOF processing clears `GINTSTS_SOF`, refreshes `frame_number`, moves due periodic QHs from inactive to ready, selects transactions, and queues them. RX FIFO processing pops `GRXSTSP`, decodes channel, byte count, packet status, and copies IN packet data into the channel buffer in slave mode.

Port interrupts read and modify `HPRT0`, clear write-one-to-clear bits, notify connect changes through `dwc2_hcd_connect()`, update root-hub change flags, and adjust FS/LS low-power clock selection when a port enables. FIFO-empty interrupts simply ask the HCD scheduler to queue more non-periodic or periodic transactions.

Host-channel dispatch starts in `dwc2_hc_intr()`. It handles channels listed in `split_order` first, preserving complete-split ordering required by USB 2.0, then processes remaining `HAINT` bits. `dwc2_hc_n_intr()` snapshots and clears the per-channel interrupt bits, validates the channel/QH/QTD, and calls typed handlers in priority order.

Transfer-complete handling updates URB lengths and completion state by endpoint type. Control transfers advance setup, data, and status phases; bulk and interrupt transfers update length and data toggle; isochronous transfers update per-frame descriptors. Cleanup releases or halts the channel, deactivates QHs, and may immediately queue more work.

Error and retry handlers encode protocol-specific recovery. STALL completes affected control, bulk, or interrupt URBs with `-EPIPE`; NAK/NYET/ACK manipulate split state, ping state, delay flags, and data toggles; transaction, babble, frame-overrun, data-toggle, and AHB errors update URB status or isochronous frame status and halt/release channels. DMA mode funnels more cases through the channel-halted path and descriptor-DMA helper hooks.

## Dependencies

The file includes Linux interrupt, DMA, USB, HCD, and hub TT headers, then depends on DWC2 local headers `core.h` and `hcd.h`. Its register access is through `dwc2_readl()`, `dwc2_writel()`, `dwc2_read_core_intr()`, and `disable_hc_int()`. It uses helper APIs from other DWC2 host files for channel cleanup, queue selection, queueing, QH deactivation, frame arithmetic, descriptor-DMA completion, TT clearing, and URB completion.

Externally, it uses Linux USB core semantics for URB status codes, endpoint types, hub transaction translator cleanup via `usb_hub_clear_tt_buffer()`, and HCD root-hub state.

## Integration Points

This file is integrated into the DWC2 host driver as the host-mode arm of the common IRQ path. `platform.c` requests `dwc2_handle_common_intr`; the common layer dispatches host-mode interrupt work here when the controller is in host mode. The scheduling side is tightly coupled to `hcd_queue.c`: interrupt completion calls `dwc2_hcd_qh_deactivate()`, while SOF and release paths call transaction selection and queueing routines supplied by the HCD core.

Descriptor-DMA mode is integrated by calls to `dwc2_hcd_complete_xfer_ddma()` and related DDMA QH lifecycle functions. Split transactions integrate with TT scheduling state created by queue initialization and with `split_order` list ordering.

## Risks

- Ordering is safety-critical. Host-channel bits can co-occur, and the file intentionally prioritizes transfer complete, NYET, transaction error, and halted handling differently for DMA and slave modes.
- Split transaction logic is fragile because missed complete-split timing can break low/full-speed devices behind high-speed hubs.
- URB and QTD lifetime is guarded by `dwc2_check_qtd_still_ok()` after handlers that may complete and free state; missing a check would risk use-after-free.
- DMA and slave mode differ substantially. Code paths that look redundant often encode hardware behavior differences, especially for channel halt and FIFO handling.
- The local source snapshot contains repeated lines in a few locations, such as repeated comments and repeated debug calls. Those should be treated as build-risk signals for this subset until the full compile result confirms whether they are harmless duplication or accidental corruption.

## Test and Build Signals

Build coverage comes from enabling the DWC2 host or dual-role driver and compiling the DWC2 HCD objects. Runtime signals include successful enumeration, stable port-connect changes, interrupt/bulk/control transfers under NAK and STALL conditions, isochronous streams, and split traffic through high-speed hubs. Useful stress cases are full-speed keyboards/audio behind a high-speed hub, bulk OUT with PING/NYET behavior, unaligned DMA buffers, and suspend/resume followed by host traffic.

Kernel logs from `dev_dbg`, `dev_vdbg`, and transfer error messages are important diagnostics. A working build should also validate that all `HCINTMSK_*`, `GINTSTS_*`, and `TSIZ_*` symbols from `hw.h` match the handlers here.
