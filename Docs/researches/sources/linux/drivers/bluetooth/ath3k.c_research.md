# Research: sources/linux/drivers/bluetooth/ath3k.c

## Purpose
`ath3k.c` is a USB firmware-download driver for Atheros AR30xx Bluetooth devices. It does not register an HCI device itself; instead it prepares certain chip revisions by loading firmware, patch, and sysconfig images so the main Bluetooth USB transport can bind later.

## Important APIs/data structures
- `struct ath3k_version`: firmware/ROM/RAM version tuple plus reference clock selector.
- USB ID tables:
  - `ath3k_table` for supported devices,
  - `ath3k_blist_tbl` to mark AR3012-style devices requiring patch/syscfg handling via `driver_info = BTUSB_ATH3012`.
- Firmware loading helpers:
  - `ath3k_load_firmware()`
  - `ath3k_load_fwfile()`
  - `ath3k_load_patch()`
  - `ath3k_load_syscfg()`
- Device state/version helpers:
  - `ath3k_get_state()`
  - `ath3k_get_version()`
  - `ath3k_set_normal_mode()`
  - `ath3k_switch_pid()`

## Control flow
- USB probe starts in `ath3k_probe()`, restricted to interface 0.
- Probe first resolves whether the device is in the AR3012 patch/syscfg blacklist table.
- For AR3012-style devices with older `bcdDevice` values:
  - `ath3k_load_patch()` checks current firmware state, reads chip version, constructs `ar3k/AthrBT_<rom>.dfu`, validates that the patch file matches ROM/build constraints, and downloads it.
  - `ath3k_load_syscfg()` reads the reference clock, constructs `ar3k/ramps_<rom>_<clk>.dfu`, and downloads the matching configuration image.
  - `ath3k_set_normal_mode()` transitions the controller out of download mode if needed.
  - `ath3k_switch_pid()` sends a vendor command to switch VID/PID so the runtime transport can re-enumerate against the normal device ID.
- Non-AR3012 devices request the monolithic `ath3k-1.fw` image and download it with `ath3k_load_firmware()`.
- Both download helpers send an initial vendor control transfer, then stream remaining bytes in bulk chunks with short sleeps to accommodate xHCI timing sensitivity.

## Dependencies
- USB core for probe/disconnect and control/bulk transfers.
- Firmware loader via `request_firmware()` / `release_firmware()`.
- Bluetooth logging helpers from `net/bluetooth/bluetooth.h`.
- Kconfig dependency on `BT_HCIBTUSB` plus `FW_LOADER`.

## Integration points
- Acts as a preparatory driver for Atheros USB Bluetooth hardware rather than a full HCI transport.
- Uses firmware filenames under `ar3k/` and `ath3k-1.fw`, so distro firmware packaging must match these conventions.
- Device-ID handling is coordinated with the main BTUSB transport stack; the PID switch is the handoff mechanism.

## Risks
- Firmware filename derivation depends on ROM version and reference clock being reported correctly.
- Patch validation compares embedded ROM/build metadata; mismatched files fail probe even if a file exists.
- Bulk-download loops assume endpoint `0x02` and fixed protocol semantics; hardware variation outside the table would fail hard.
- Returning `-ENODEV` for already-updated AR3012 firmware means another driver must handle the post-boot device state correctly.

## Test/build signals
- Build signals:
  - gated by `CONFIG_BT_ATH3K`,
  - `MODULE_FIRMWARE(ATH3K_FIRMWARE)` advertises at least the monolithic image requirement.
- Runtime signals:
  - log messages for missing patch/syscfg/firmware files,
  - version/state-gated flow visible through BT debug/error logging,
  - successful AR3012 path typically triggers PID switching and re-enumeration rather than persistent binding.
