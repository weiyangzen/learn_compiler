# Research: sources/linux/drivers/bluetooth/hci_bcm4377.c

## Purpose
`hci_bcm4377.c` is a PCIe Bluetooth driver for Broadcom 4377/4378/4387/4388 devices. Unlike simple UART H4 drivers, it boots controller firmware through BAR-mapped MMIO and DMA, sets up a custom ring-based IPC transport, parses OTP/board metadata to locate firmware blobs, and exposes the controller as an `HCI_PCI` device.

## Important APIs/data structures
- `struct bcm4377_data` is the central device state: PCI device, HCI device, mapped BARs, firmware/OTP metadata, one completion object, DMA-backed IPC context, ring state, and all transfer/completion rings.
- `struct bcm4377_transfer_ring` models host/device message rings with message-id bitmap allocation, DMA buffers, optional mapped payload pools, doorbell routing, and waitable completions.
- `struct bcm4377_completion_ring` models device completion/event rings and the set of transfer rings they serve.
- `struct bcm4377_context` and `struct bcm4377_ring_state` are DMA-shared IPC metadata consumed by firmware.
- `bcm4377_enqueue()` writes ring entries, allocates message IDs, optionally waits for acknowledgements, wakes sleeping hardware, and rings MMIO doorbells.
- `bcm4377_poll_completion_ring()` / `bcm4377_handle_completion()` drain completions in IRQ context and dispatch to ACK handling or HCI frame delivery.
- `bcm4377_boot()` DMA-loads the `.bin` firmware blob and waits for firmware bootstage transition.
- `bcm4377_setup_rti()` transitions the device’s RTI state machine and installs the shared IPC context.

## Control flow
- Probe path:
  - `bcm4377_probe()` sets a constrained DMA mask, allocates state, prepares DMA rings/context, derives board type from DMI/OF, applies ASPM quirks, resets/enables PCIe, initializes BAR windows, parses OTP for stepping/vendor, allocates MSI, requests IRQ, allocates `hci_dev`, boots firmware, starts RTI, and finally registers the HCI device.
- Firmware/bootstrap path:
  - `bcm4377_request_blob()` chooses firmware/PTB filenames from chip ID, OTP stepping, board type, and vendor.
  - `bcm4377_boot()` exposes firmware DMA address through MMIO and waits for `bootstage == 2`.
  - `bcm4377_setup_rti()` moves RTI to state 1 then 2 and marks the control completion ring ready.
- HCI open/close path:
  - `bcm4377_hci_open()` creates all completion rings first, then all transfer rings, unwinding carefully on failure.
  - `bcm4377_hci_close()` destroys all transfer and completion rings.
- HCI setup path:
  - `bcm4377_hci_setup()` optionally sends calibration data, then PTB/regulatory data, then validates the BDADDR and enables the `USE_BDADDR_PROPERTY` quirk for placeholder addresses.
- Data path:
  - `bcm4377_hci_send_frame()` maps HCI command/ACL/SCO packets to the appropriate H2D ring.
  - IRQ handler `bcm4377_irq()` updates bootstage/RTI state and drains control/HCI/ACL/SCO completion rings.
  - Event completions allocate `skb`s and inject frames into `hci_recv_frame()`.
- PM path:
  - Suspend calls `hci_suspend_dev()` and writes `QUIESCE`.
  - Resume writes `UNQUIESCE` then calls `hci_resume_dev()`.

## Dependencies
- Bluetooth core: `hci_core`, synchronous HCI command helpers, standard HCI stat accounting.
- PCI/MSI/MMIO/DMA APIs: `pcim_enable_device`, `pcim_iomap`, `pci_alloc_irq_vectors`, `dma_alloc_coherent`, `dmam_alloc_coherent`.
- Firmware loading: `request_firmware` / `firmware_request_nowarn`.
- Platform description: DMI and OF properties for board type and calibration blobs.

## Integration points
- Registers as a `pci_driver` named `hci_bcm4377`.
- Publishes an `hci_dev` with `open`, `close`, `send`, `setup`, and `set_bdaddr` hooks.
- Integrates chip-specific quirks through `struct bcm4377_hw` tables.
- Consumes OTP data to select firmware names and controller quirks.
- Delivers inbound traffic directly to Bluetooth core without the generic UART stack.

## Risks
- The ring/doorbell protocol is firmware-specific and partially reverse-engineered; many “configurable” fields are documented here as effectively hardcoded by firmware.
- Message generation and bitmap tracking must stay synchronized; stale completions or ID leaks can wedge the transport.
- Firmware boot and RTI transition timeouts are fatal and depend on exact MMIO/DMA programming.
- OTP parsing is strict; malformed vendor/stepping strings break firmware name resolution.
- The driver relies on MSI because legacy interrupts cause IRQ storms; platforms lacking workable MSI would fail.
- Some calibration/PTB commands are known to fail on newer firmware and are intentionally ignored in specific cases, which makes diagnostics subtle.

## Test/build signals
- Build signals:
  - Static assertions on ring/control structure sizes protect the firmware ABI.
  - `MODULE_FIRMWARE()` entries declare expected `.bin` and `.ptb` assets for all supported chip families.
- Runtime signals:
  - Successful transitions to `bootstage == 2` and `rti_status == 2` are the primary bring-up gates.
  - “all rings allocated/prepared” and successful ring creation during `hci_open` indicate IPC readiness.
  - IRQ-driven completion processing and HCI frame delivery validate ring configuration under load.
