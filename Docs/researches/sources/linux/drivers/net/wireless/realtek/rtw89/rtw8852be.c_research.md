# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852be.c

## Purpose

`rtw8852be.c` is the PCI bus registration shim for Realtek RTL8852BE devices. It binds PCI IDs to the shared `rtw8852b_chip_info`, supplies AX-generation PCI HCI parameters, and registers a `pci_driver` that delegates probe, remove, power management, and PCI error handling to the common rtw89 PCI layer.

## Important APIs and Data Structures

- `rtw8852b_pci_info`: `struct rtw89_pci_info` describing PCIe generation hooks, descriptor modes, tag and burst sizes, DMA stop/busy registers, interrupt operations, LTR handling, RPP parsing, and DMA address table selection.
- `rtw89_8852be_info`: `struct rtw89_driver_info` connecting `.chip = &rtw8852b_chip_info` with the PCI bus info.
- `rtw89_8852be_id_table`: PCI device ID table for Realtek vendor ID with device IDs `0xb852` and `0xb85b`.
- `rtw89_8852be_driver`: `struct pci_driver` named `rtw89_8852be`, using `rtw89_pci_probe`, `rtw89_pci_remove`, `rtw89_pm_ops`, and `rtw89_pci_err_handler`.
- `MODULE_DEVICE_TABLE`, `module_pci_driver`, and module metadata expose the driver to kernel module loading and device matching.

## Control Flow

At module load, `module_pci_driver()` registers `rtw89_8852be_driver`. PCI core matches devices against `rtw89_8852be_id_table`; matched entries carry `rtw89_8852be_info` through `driver_data`. Probe then enters the common PCI path, which can recover the chip descriptor and `rtw8852b_pci_info` from the driver info. Removal and error recovery are similarly delegated to shared PCI helpers.

## Dependencies

Direct dependencies are Linux `module.h` and `pci.h`, plus local `pci.h`, `reg.h`, and `rtw8852b.h`. The file depends on common PCI callbacks and register constants but does not implement device logic itself.

## Integration Points

- PCI device matching for `0xb852` and `0xb85b`.
- Common rtw89 PCI transport through the function pointers in `rtw8852b_pci_info`.
- Shared RTL8852B chip behavior through `rtw8852b_chip_info`.
- Kernel power management through `.driver.pm = &rtw89_pm_ops`.
- PCI error handling through `.err_handler = &rtw89_pci_err_handler`.

## Risks

- PCI info fields must match the HCI generation and descriptor layout expected by `rtw8852b_chip_info`; wrong truncation, tag, or RPP settings would break TX/RX DMA.
- The `tx_dma_ch_mask` enables only ACH4-ACH7 and CH10-CH11; queue mapping assumptions must stay aligned with the common PCI layer.
- `ssid_quirks` is null, so board-specific quirks cannot be applied through this BE entry unless added explicitly.
- A wrong `driver_data` pointer would make probe bind the wrong chip/bus configuration.

## Test and Build Signals

- Build should validate all PCI register constants, struct fields, and callback names.
- Runtime probe should show the `rtw89_8852be` module binding the listed PCI IDs and entering `rtw89_pci_probe`.
- Functional signals include successful DMA ring initialization, interrupts, TX/RX traffic, suspend/resume, and PCI AER recovery without descriptor or RPP parse errors.
