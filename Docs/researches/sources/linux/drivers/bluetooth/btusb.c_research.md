# Research: sources/linux/drivers/bluetooth/btusb.c

## Purpose
`btusb.c` is the main generic Bluetooth USB transport driver. It binds many vendor/device families behind one HCI USB transport, manages endpoint discovery, URB submission and completion for event/ACL/SCO/diag traffic, suspend/resume handling, and vendor-specific setup hooks for Intel, Broadcom, Realtek, Qualcomm, MediaTek, Marvell, CSR, and others.

## Important APIs/data structures
- `struct btusb_data`: central per-device state storing the `hci_dev`, USB interfaces/endpoints, anchors for active/deferred URBs, locks, RX fragment buffers, vendor-specific callbacks, PM state, and feature flags.
- USB ID tables:
  - `btusb_table` for primary matches.
  - `quirks_table` for secondary behavior flags.
- Receive path helpers:
  - `btusb_recv_intr()`, `btusb_recv_bulk()`, `btusb_recv_isoc()` reconstruct HCI event/ACL/SCO frames from USB transfer buffers.
  - `btusb_recv_event()` and vendor overrides such as `btusb_recv_event_realtek()` or `btusb_recv_evt_qca()`.
- URB lifecycle:
  - `btusb_submit_intr_urb()`, `btusb_submit_bulk_urb()`, `btusb_submit_isoc_urb()`, `btusb_submit_diag_urb()`
  - completion handlers `btusb_intr_complete()`, `btusb_bulk_complete()`, `btusb_isoc_complete()`, `btusb_diag_complete()`, `btusb_tx_complete()`
- HCI operations:
  - `btusb_open()`, `btusb_close()`, `btusb_flush()`, `btusb_send_frame()`
  - vendor variants such as `btusb_send_frame_intel()` and `btusb_send_frame_mtk()`
- Setup hooks:
  - `btusb_setup_realtek()`, `btusb_setup_qca()`, Broadcom patchram setup, Intel configuration, MediaTek setup/shutdown.
- PM and lifecycle:
  - `btusb_probe()`, `btusb_disconnect()`, `btusb_suspend()`, `btusb_resume()`
- Vendor-specific support structures:
  - Realtek coredump headers/flags
  - Qualcomm dump metadata and version tables
  - MediaTek ISO-over-interrupt coordination

## Control flow
1. `btusb_probe()` matches a USB interface, optionally remaps behavior through `quirks_table`, discovers endpoints, allocates `btusb_data` and `hci_dev`, and installs baseline or vendor-specific callbacks.
2. Probe configures per-vendor setup:
   - Intel: `btintel_configure_setup()`, Intel send/reset behavior, Intel private storage.
   - Broadcom: patchram or Apple setup and optional diag interface.
   - Realtek: `btrtl_set_driver_name()`, `btusb_setup_realtek()`, Realtek reset/hw_error hooks, Realtek private storage.
   - Qualcomm: USB-side firmware download, QCA dump handling, reset/shutdown hooks.
   - MediaTek: transport override, setup/shutdown/reset hooks, extra private storage.
3. `hci_register_dev()` publishes the HCI device. On open, `btusb_open()` may run USB-path firmware setup before starting URBs.
4. Active USB traffic flows through interrupt/bulk/isochronous URBs. Completion handlers reassemble frames, update stats, resubmit URBs while running, and cancel synchronous HCI commands on transport failures where needed.
5. TX packets are converted to control, bulk, or isoc URBs depending on packet type and vendor rules, then sent immediately or deferred while suspending.
6. Suspend stops traffic, may enable remote wake/OOB wake, and adjusts Realtek reset-resume behavior. Resume rebuilds URBs, replays deferred TX, and calls any vendor resume hook.
7. Disconnect unregisters the HCI device, releases claimed interfaces, and frees transport state.

## Dependencies
- USB core: interface matching, endpoint parsing, URBs, control/bulk/isoc pipes, autosuspend, and reset handling.
- Bluetooth core: HCI device allocation/registration, frame parsing, sync command cancellation, diag/coredump support, vendor quirk APIs.
- Vendor helpers from sibling drivers:
  - `btintel.h`
  - `btbcm.h`
  - `btrtl.h`
  - `btmtk.h`
- Optional GPIO/OF/IRQ support for reset lines and out-of-band wake signals.
- Debugfs for the `force_poll_sync` runtime toggle.

## Integration points
- Acts as the transport bridge from USB hardware to the Linux Bluetooth stack on bus type `HCI_USB`.
- Uses `btrtl.c` for Realtek identification, firmware loading, quirks, and shutdown reset.
- Uses `btintel`, `btbcm`, and `btmtk` helper modules for vendor-specific setup flows rather than duplicating firmware logic inline.
- Registers coredump hooks for Qualcomm and delegates Realtek coredump triggering through `hci_dev` dump callbacks.
- Power-management behavior integrates with USB autosuspend and system suspend, including transport-specific resume requirements.

## Risks
- This file multiplexes many vendors behind one probe path; regressions in flag selection or interface claiming can affect unrelated hardware families.
- URB resubmission and RX fragment handling are sensitive to race conditions around suspend, disconnect, and command-cancel paths.
- Vendor setup may run before URBs start; failures there prevent the controller from ever becoming operational.
- Realtek and Qualcomm setup paths depend on external firmware assets and transport-specific assumptions such as USB endpoint switching during DFU.
- ISO/SCO behavior is full of compatibility quirks, including alternate setting selection, continuous TX requirements, and fake/buggy controllers.
- PM logic is subtle: autosuspend, remote wake, OOB wake IRQs, reset-resume, and deferred TX all interact.

## Test/build signals
- Build signals: optional vendor support is gated by config-dependent helper usage, but the driver itself always registers via `module_usb_driver(btusb_driver)`.
- Runtime success signals:
  - `hci_register_dev()` succeeds during probe.
  - `btusb_open()` can submit interrupt and bulk URBs.
  - Vendor setup hooks log firmware version or patch application details.
  - RX/TX statistics increase in completion handlers.
- Runtime failure signals:
  - Endpoint discovery or interface claiming fails during probe.
  - URB submission/resubmission logs errors and may cancel in-flight HCI sync commands.
  - Firmware download helpers emit explicit missing-file/version-mismatch logs.
  - Suspend may return `-EBUSY` when autosuspend collides with active discovery or in-flight TX.
