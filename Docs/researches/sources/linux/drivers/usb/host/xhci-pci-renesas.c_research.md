# Research: sources/linux/drivers/usb/host/xhci-pci-renesas.c

## Purpose

`xhci-pci-renesas.c` is a Renesas PCI xHCI wrapper that ensures supported Renesas controllers have firmware running before handing the device to the common xHCI PCI probe.

## Important APIs/Data Structures

- `RENESAS_*` register constants describe PCI config-space firmware, ROM, status, and data registers.
- `renesas_fw_check_running()` inspects the firmware status state machine.
- `renesas_fw_verify()` validates basic firmware image size, magic, and version pointer bounds.
- `renesas_fw_download_image()` writes alternating `DATA0`/`DATA1` dwords and polls set-data bits for both RAM and ROM flows.
- `renesas_fw_download()` performs RAM firmware download.
- `renesas_check_rom()`, `renesas_check_rom_state()`, `renesas_rom_erase()`, and `renesas_setup_rom()` manage optional external ROM.
- `renesas_xhci_check_request_fw()` chooses between already-running firmware, existing ROM, requested firmware file, ROM programming, and RAM fallback.
- `xhci_pci_renesas_probe()` runs the firmware path and then calls `xhci_pci_common_probe()`.

## Control Flow

Probe checks whether external ROM exists and whether it already contains a successful firmware result. It then checks whether firmware is already running from config-space status. If firmware is needed, it requests `renesas_usb_fw.mem`, validates it, and tries to program external ROM when present; if ROM programming fails or no ROM exists, it downloads firmware into controller RAM. After firmware is available, the code delegates all normal xHCI PCI setup to `xhci_pci_common_probe()`. Removal is the shared `xhci_pci_remove()`.

## Dependencies

The file depends on PCI config access, firmware loading, unaligned little-endian helpers, ACPI/module infrastructure, and the common xHCI PCI API from `xhci-pci.h`. It imports the `xhci` namespace to use exported PCI glue.

## Integration Points

The driver binds Renesas PCI IDs `0x0014` and `0x0015`. `xhci-pci.c` declines those devices when `CONFIG_USB_XHCI_PCI_RENESAS` is enabled, allowing this firmware-aware driver to claim them first. After firmware preparation, the rest of enumeration, HCD creation, PM, interrupts, and quirks come from the common PCI driver.

## Risks

Firmware/ROM status handling is timing-sensitive and uses busy polling. Bad firmware size or header is rejected, but image semantic correctness is delegated to hardware. ROM erase/programming is destructive to external ROM contents. If firmware request fails and no valid ROM fallback exists, probe fails. Several hardware states require poweroff/reboot because stale lock or download-enable bits cannot be safely recovered.

## Test/Build Signals

Build requires Renesas PCI xHCI support and firmware class support. Runtime signals include successful load of `renesas_usb_fw.mem`, absence of timeout/error status logs, and eventual success from `xhci_pci_common_probe()`. Both ROM-present and ROM-absent hardware paths should be tested.
