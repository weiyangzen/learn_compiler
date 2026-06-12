# Research: sources/linux/drivers/usb/host/octeon-hcd.c

## Purpose

`octeon-hcd.c` implements a full USB host controller driver for Cavium/Marvell Octeon DWC-OTG based USB host blocks. Unlike the OHCI glue files nearby, this file owns the host-controller scheduling model: it initializes Octeon USB clocks and PHY state, exposes a `struct hc_driver` to the USB core, maps URBs to internal pipes and transactions, programs host channels, services hardware interrupts, emulates a one-port root hub, and tears the controller down at platform-driver removal.

The driver supports DMA mode on most Octeon variants and a non-DMA FIFO mode for CN31XX errata. It also has model-specific workarounds, including avoiding channel 3 on CN5XXX and boosting IOB priority on CN52XX/CN56XX.

## Important APIs and Data Structures

- `struct octeon_hcd` is the controller-private state stored in `usb_hcd.hcd_priv`. It contains the spinlock, initialization flags, USB block index, idle channel bitmask, cached `HPRT` state, channel-to-pipe map, idle and active pipe lists, frame counter, active split transaction pointer, and software TX FIFOs.
- `struct cvmx_usb_pipe` represents an endpoint-level USB pipe. It tracks endpoint address/type/direction, speed, hub split metadata, max packet and multi count, DATA PID toggle, scheduling interval, next frame, hardware channel, flags, and queued transactions.
- `struct cvmx_usb_transaction` represents one queued URB transaction. It stores physical data/setup addresses, buffer lengths, isochronous packet metadata, transfer progress, retries, current stage, and back-pointer to the URB.
- `struct cvmx_usb_port_status` is an internal root-port snapshot used to synthesize USB hub status bits.
- `struct cvmx_usb_tx_fifo` queues word-aligned non-DMA OUT payloads before writing hardware FIFOs.
- `octeon_hc_driver` is the USB-core integration table. It supplies `.irq`, `.start`, `.stop`, `.urb_enqueue`, `.urb_dequeue`, `.endpoint_disable`, `.get_frame_number`, `.hub_status_data`, `.hub_control`, `.map_urb_for_dma`, and `.unmap_urb_for_dma`.
- Register access is centralized through `cvmx_usb_read_csr32()`, `cvmx_usb_write_csr32()`, `USB_SET_FIELD32()`, and register/bitfield unions from `octeon-hcd.h`.
- DMA mapping uses custom bounce-buffer hooks, `octeon_map_urb_for_dma()` and `octeon_unmap_urb_for_dma()`, because hardware always transfers full 32-bit words and may need a temporary buffer for short or unaligned tails.

## Control Flow

Probe starts in `octeon_usb_probe()`. It reads the parent USBN node clock frequency and reference-clock type, derives `CVMX_USB_INITIALIZE_FLAGS_*`, obtains a USB index from the memory resource, fixes up missing IRQ mappings, coerces a 64-bit DMA mask, applies model-specific IOB/channel errata, allocates an HCD, initializes lists and locks, calls `cvmx_usb_initialize()`, and finally registers with `usb_add_hcd()`.

Hardware initialization in `cvmx_usb_initialize()` performs the Octeon power-on reset, reference-clock, PHY reset, host-mode, AHB, GUSBCFG, interrupt-mask, HCFG, and FIFO setup sequence. It retries initialization if immediate disconnect or port interrupts appear after reset, calling `cvmx_usb_shutdown()` between attempts.

URB submission enters `octeon_usb_urb_enqueue()`. The driver links the URB to the USB endpoint, creates a `cvmx_usb_pipe` on first use of an endpoint, computes transfer type and device speed, walks the USB topology to find high-speed hub split information for full/low-speed devices, then submits a type-specific transaction. Isochronous URBs get a private `cvmx_usb_iso_packet` array stored temporarily in `urb->setup_packet`.

Scheduling is driven by `cvmx_usb_schedule()`. It chooses ready pipes by transfer type through `cvmx_usb_next_pipe()` and `cvmx_usb_find_ready_pipe()`, assigns idle hardware channels, and calls `cvmx_usb_start_channel()`. Periodic transfers are prioritized on SOF interrupts; control and bulk run otherwise. Split transactions are serialized with `active_split`.

`cvmx_usb_start_channel()` programs channel interrupt masks, DMA addresses, split registers, transfer-size registers, endpoint characteristics, transfer-type fixups, PIDs, and then enables the channel. Control-specific setup/data/status stage programming is delegated to `cvmx_usb_start_channel_control()`. Non-DMA mode additionally queues and writes TX FIFO data.

Interrupt handling enters `octeon_usb_irq()`, which locks and calls `cvmx_usb_poll()`. Polling updates the frame counter, clears global interrupt status, services non-DMA RX/TX FIFOs, handles port/disconnect events via `usb_hcd_poll_rh_status()`, polls each pending host channel through `cvmx_usb_poll_channel()`, and runs the scheduler again.

Channel completion in `cvmx_usb_poll_channel()` disables channel interrupts, detaches the pipe, calculates transferred bytes from `HCTSIZ` and `HCCHAR`, updates toggles and retry state, interprets STALL, transaction, babble, data-toggle, NYET, ACK, NAK, and unplug-like cases, and dispatches to transfer-type handlers. Completed transactions go through `cvmx_usb_complete()` and `octeon_usb_urb_complete_callback()`, which unlink and give back the URB outside the controller lock.

Root-hub operations are handled by `octeon_usb_hub_status_data()` and `octeon_usb_hub_control()`. The emulated hub has one port, supports power-on and reset, reports connection/enabled/powered/speed bits, and treats suspend, indicators, and real overcurrent control as unsupported or no-op.

Removal runs `octeon_usb_remove()`: unregister HCD, lock the controller, call `cvmx_usb_shutdown()`, unlock, and release the HCD.

## Dependencies

This file depends on Linux USB HCD APIs (`usb_create_hcd`, `usb_add_hcd`, URB link/unlink/giveback helpers, root-hub helpers), platform-driver and OF APIs, DMA mask coercion, IRQ mapping, spinlocks, kernel lists, and delay primitives. It also depends heavily on Octeon platform interfaces and macros such as `OCTEON_IS_MODEL()`, `octeon_get_clock_rate()`, `cvmx_read64_uint64()`, `cvmx_write64_uint64()`, `cvmx_write_csr()`, `CVMX_IOB_N2C_L2C_PRI_CNT`, `CVMX_SYNCW`, and the register definitions in `octeon-hcd.h`.

The file includes adjacent Octeon register definitions, but otherwise does not rely on the generic OHCI core. It implements a distinct `hc_driver`.

## Integration Points

- Platform binding: matches `compatible = "cavium,octeon-5750-usbc"` through `octeon_usb_match`.
- Device tree: expects a parent USBN node with `clock-frequency` or `refclk-frequency`, and optionally `cavium,refclk-type` or `refclk-type`.
- USB core: registers `octeon_hc_driver` with `usb_add_hcd()` and uses endpoint `hcpriv` for pipe ownership plus URB `hcpriv` for transaction ownership.
- Hardware: programs Octeon USBN and USBC CSRs directly and maps USB index from high address bits of the memory resource.
- IRQ subsystem: uses `platform_get_irq()` when available and falls back to a hard-coded hardware IRQ mapping for defective device trees.
- Power management integration is minimal in this file; wakeup is enabled on the controller device, but no explicit system PM callbacks are registered.

## Risks

- The driver stores isochronous private packet metadata in `urb->setup_packet`; this relies on that field being unused for isochronous transfers and could surprise code that assumes setup packet ownership.
- Scheduling and completion are lock-sensitive. `octeon_usb_urb_complete_callback()` deliberately drops the spinlock for `usb_hcd_giveback_urb()`, so state must already be unlinked and consistent.
- Non-DMA mode is timing-sensitive because RX FIFO polling must keep up to avoid overflow and scheduling avoids the end of a frame.
- Split transaction handling is complex: `active_split`, `split_sc_frame`, stage parity, NYET rewind logic, and isochronous OUT 188-byte chunks all create high regression risk.
- Hardware errata paths are model-dependent. CN31XX, CN5XXX, CN52XX, and CN56XX behavior cannot be fully validated without target hardware.
- Error returns in probe often collapse to `-1`, losing the original failure reason.
- Root-hub behavior is intentionally limited to a single port and does not support real power-off, suspend, indicators, or Octeon overcurrent control.
- The custom bounce-buffer path is necessary for 32-bit transfer granularity; mistakes can corrupt short IN/OUT transfers or leak temporary buffers.

## Test and Build Signals

- Build signals: this file should compile only for Octeon-capable configurations with the required CVMX/Octeon headers and `octeon-hcd.h`. Relevant signals include successful compilation of `octeon_hc_driver`, platform driver registration, and no missing Octeon CSR symbols.
- Runtime probe signals: device tree clock/refclk parsing, DMA mask setup, `cvmx_usb_initialize()` returning zero, `usb_add_hcd()` success, and the `Registered HCD for port ... on irq ...` info log.
- USB behavior signals: root hub reports one port, reset/power requests succeed, device connection change wakes the root hub poller, bulk/control/interrupt/iso URBs complete with sane `actual_length` and status, and endpoint disable drains pipe transactions.
- Hardware regression signals: no repeated `controller reset failed` retries, no `Channel interrupt without halt`, no negative transfer byte warning, no FIFO underrun/overflow symptoms in non-DMA mode, and stable behavior under split transactions through high-speed hubs.
