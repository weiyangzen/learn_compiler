# Research: sources/linux/drivers/bluetooth/btbcm.c

## Purpose
`btbcm.c` provides shared Broadcom Bluetooth controller support used by transport drivers. Its responsibilities are controller reset/identification, patchram firmware loading, default-BDADDR detection and remediation, optional EFI/device-tree naming assistance, informational logging, and final Broadcom-specific HCI quirk setup.

## Important APIs/data structures
- Exported helper APIs:
  - `btbcm_check_bdaddr()`
  - `btbcm_set_bdaddr()`
  - `btbcm_read_pcm_int_params()`
  - `btbcm_write_pcm_int_params()`
  - `btbcm_patchram()`
  - `btbcm_initialize()`
  - `btbcm_finalize()`
  - `btbcm_setup_patchram()`
  - `btbcm_setup_apple()`
- Helper data:
  - default/invalid BDADDR constants for several Broadcom chip revisions,
  - `struct bcm_subver_table` and the `bcm_uart_subver_table` / `bcm_usb_subver_table` mappings from LMP subversion to human-readable chip names.
- Internal helper routines:
  - `btbcm_reset()`
  - `btbcm_read_local_name()`
  - `btbcm_read_local_version()`
  - `btbcm_read_verbose_config()`
  - `btbcm_read_controller_features()`
  - `btbcm_read_usb_product()`
  - `btbcm_get_board_name()`
  - optional `btbcm_set_bdaddr_from_efi()`

## Control flow
- `btbcm_setup_patchram()` is the main high-level path: call `btbcm_initialize()`, potentially load patchram, then call `btbcm_finalize()` to re-initialize and validate final state.
- `btbcm_initialize()`:
  - resets the controller,
  - reads local version to obtain revision/subversion,
  - optionally reads verbose config info,
  - prints controller features and local name when not in autobaud mode,
  - resolves a chip name from the USB/UART subversion table,
  - builds an ordered list of candidate firmware filenames using chip name, optional USB VID:PID postfix, and optional device-tree board name,
  - requests the first matching `.hcd` patch file and, if found, downloads it via `btbcm_patchram()`.
- `btbcm_patchram()` sends the Broadcom “Download Minidrv” opcode, waits 50 ms, interprets the firmware blob as a sequence of HCI command headers plus payloads, sends each command synchronously, then waits 250 ms after completion.
- `btbcm_finalize()` reruns `btbcm_initialize()` if firmware was loaded, checks/repairs the BDADDR, and sets `HCI_QUIRK_STRICT_DUPLICATE_FILTER`.
- `btbcm_check_bdaddr()` reads the public BDADDR, compares it against a list of known invalid/default Broadcom addresses, tries to replace it from an EFI variable when available, and otherwise marks the controller with `HCI_QUIRK_INVALID_BDADDR`.
- `btbcm_setup_apple()` is a lighter Apple-oriented path that resets the controller, reads/logs verbose config, USB product, controller features, and local name, then sets the duplicate-filter quirk without patch loading.

## Dependencies
- BlueZ HCI core for synchronous HCI commands, quirks, and logging.
- Firmware loader for `.hcd` patch files.
- Optional platform services:
  - EFI runtime variables for BDADDR fallback,
  - device tree root compatible string for board-specific firmware naming,
  - DMI matching for broken transmit-power read workarounds.
- Broadcom protocol definitions from `btbcm.h`.

## Integration points
- Intended to be called by Broadcom-capable USB/UART transport drivers rather than bound to hardware directly.
- Exports GPL symbols for use across the Bluetooth driver subtree.
- Firmware naming integrates USB product IDs, chip subversions, and optional DT board names to support per-board patch variants.
- Sets Bluetooth core quirks that alter later generic HCI behavior.

## Risks
- Firmware loading assumes `.hcd` content is a valid concatenation of HCI command records; corruption is only detected when a command length overruns the remaining blob or a command fails.
- BDADDR validation is based on a fixed table of known default addresses; new invalid defaults would require code updates.
- Reset and re-initialize sequencing is transport-sensitive; callers need to use the intended initialize/finalize flow or risk stale state after patch download.
- The firmware filename search order is subtle; packaging errors may cause fallback to generic images or no firmware found at all.

## Test/build signals
- Build signals:
  - enabled by `CONFIG_BT_BCM`,
  - exported symbols indicate it is a shared helper module rather than a transport driver.
- Runtime signals:
  - detailed `bt_dev_info` messages for chip ID, features, local name, selected patch file, and default-address fallback,
  - explicit logging of all attempted firmware filenames when no patch is found,
  - DMI-based `HCI_QUIRK_BROKEN_READ_TRANSMIT_POWER` activation for specific Apple systems.
