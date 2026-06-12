# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8723de.c

## Purpose

`rtw8723de.c` is the PCI bus glue module for Realtek RTL8723DE devices. It matches the PCI device ID, attaches `rtw8723d_hw_spec`, and delegates actual device management to common `rtw88` PCI callbacks.

## Important APIs/Data Structures

- `rtw_8723de_id_table[]` matches `PCI_VENDOR_ID_REALTEK` device `0xD723` and stores `rtw8723d_hw_spec` in `.driver_data`.
- `rtw_8723de_driver` is a `struct pci_driver` using `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pci_shutdown`, common PM ops, and PCI error handlers.
- `MODULE_DEVICE_TABLE(pci, ...)` exposes modalias data.
- `module_pci_driver()` supplies standard module init/exit registration.

## Control Flow

The PCI core calls `rtw_pci_probe()` for matching hardware. The common probe reads `.driver_data`, obtains `rtw8723d_hw_spec`, and continues with shared PCI setup plus chip-specific operations. Remove, shutdown, PM, and PCI error recovery all use common `rtw88` PCI infrastructure.

## Dependencies

The file depends on Linux PCI/module headers, common PCI support in `pci.h`, and the chip descriptor declaration in `rtw8723d.h`.

## Integration Points

This is the PCI entry point for RTL8723D. It bridges PCI modalias matching to the chip implementation in `rtw8723d.c` and the common PCI transport layer.

## Risks

- Incorrect PCI ID or driver data prevents binding or binds hardware to the wrong chip spec.
- PCI error recovery and PM behavior are entirely delegated; regressions in common PCI code affect this module.
- Because the file is intentionally thin, feature changes should normally happen in common PCI code or `rtw8723d.c`, not here.

## Test/Build Signals

Build signals include successful module compilation and PCI modalias generation. Runtime signals include automatic binding to device `10ec:d723`, successful `rtw_pci_probe()`, firmware load, interface creation, suspend/resume, shutdown, and PCI error-recovery paths.
