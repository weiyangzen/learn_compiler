# Research: sources/linux/drivers/bluetooth/btmtk.c

## Purpose
Provides MediaTek Bluetooth helper logic shared across transports, especially firmware download, WMT command framing expectations, coredump registration/processing, BDADDR programming, USB-specific reset/register access, and USB ISO transport support.

## Important APIs/data structures
- Firmware helpers: `btmtk_fw_get_filename()`, `btmtk_setup_firmware_79xx()`, and `btmtk_setup_firmware()`.
- Crash handling: `btmtk_register_coredump()`, `btmtk_process_coredump()`, `btmtk_coredump()`, `btmtk_coredump_hdr()`, and `btmtk_coredump_notify()`.
- Reset and identity helpers: `btmtk_reset_sync()`, `btmtk_set_bdaddr()`, `btmtk_usb_subsys_reset()`, `btmtk_usb_id_get()`, and register read/write helpers.
- USB WMT transport: `btmtk_usb_hci_wmt_sync()` plus `btmtk_usb_submit_wmt_recv_urb()` and `btmtk_usb_wmt_recv()`.
- USB data path helpers: `btmtk_usb_recv_acl()`, `alloc_mtk_intr_urb()`, `btmtk_recv_isopkt()`, `btmtk_submit_intr_urb()`, and `btmtk_usb_isointf_init()`.
- Shared runtime state is held in `struct btmtk_data`, especially `flags`, `dev_id`, USB endpoints/interfaces, and `cd_info`.

## Control flow
- Shared firmware setup has two variants. `btmtk_setup_firmware()` handles older images by powering on data RAM, skipping a 30-byte header, streaming 250-byte WMT patch chunks, then issuing `BTMTK_WMT_RST`. `btmtk_setup_firmware_79xx()` parses MediaTek patch metadata structures, optionally filters sections for MT6639, negotiates section download state with repeated WMT patch commands, then streams each section body.
- `btmtk_reset_sync()` wraps a transport-specific `reset_sync` callback in the HCI command queue lock, so transports can trigger synchronized recovery without duplicating the queueing logic.
- Coredump registration stores metadata in `struct btmtk_data` and hands three callbacks to the HCI devcoredump layer. `btmtk_process_coredump()` lazily opens a dump, appends packets, and completes once the textual `"coredump end"` marker appears after enough fragments.
- USB WMT commands set a wait bit, send HCI opcode `0xfc6f`, explicitly poll the control pipe for the vendor event, parse the returned WMT opcode/status, and wake the blocked sender when the event path clears the wait bit.
- `btmtk_usb_setup()` is the main USB bring-up path: read device identity and firmware version, register coredump handling, choose the correct firmware path by device ID, download firmware if needed, enable the Bluetooth protocol through WMT function control, optionally initialize the ISO interrupt interface, and apply low-power parameters on older families.
- USB reset and ISO helpers support transport drivers that embed this shared file rather than reimplementing chipset-specific control transfers.

## Dependencies
- Linux firmware loader, USB core, URBs, iopoll, and delayed-work APIs.
- Bluetooth HCI core APIs: synchronous command helpers, HCI devcoredump, diagnostic receive path, Microsoft opcode capability registration, and Android capability registration.
- MediaTek transport implementations pass in a `wmt_cmd_sync_func_t` callback and rely on the exported helpers declared in `btmtk.h`.

## Integration points
- Exported symbols are designed for MediaTek SDIO, UART, and USB transport drivers.
- USB-specific logic assumes `struct btmtk_data` is embedded as HCI private data and populated with USB interfaces/endpoints by the parent transport driver.
- The file is gated by `CONFIG_BT_MTK` and `CONFIG_BT_HCIBTUSB_MTK`, with inline `-EOPNOTSUPP` stubs provided in the header when disabled.

## Risks
- Firmware download correctness depends on transport callbacks correctly implementing WMT semantics; the shared code assumes consistent event formatting and timeout behavior.
- The 79xx path parses firmware-owned metadata structures directly and relies on section sizes/offsets without deep bounds validation beyond coarse checks.
- USB WMT synchronization depends on private wait bits and cloned event SKBs; missed wakeups or a malformed event can strand setup/reset flows.
- `btmtk_process_coredump()` treats a string suffix as the completion signal, so transport framing mistakes can leave dumps open or prematurely complete them.
- USB subsystem reset uses hard-coded MMIO/control-register sequences that vary by device ID; a wrong device classification can cause recovery to fail or touch the wrong registers.

## Test/build signals
- Build signals include multiple `EXPORT_SYMBOL_GPL(...)` entries and `MODULE_FIRMWARE(...)` declarations for MediaTek blobs.
- Runtime success signals include WMT status codes reaching `BTMTK_WMT_PATCH_DONE`/`BTMTK_WMT_ON_DONE`, valid device IDs, successful HCI reset after setup, and optional ISO URB submission.
- Runtime failure signals are explicit `bt_dev_err()` reports for firmware request failures, WMT timeouts, register/control-transfer failures, reset polling timeouts, malformed coredump streams, and corrupted ISO packets.
