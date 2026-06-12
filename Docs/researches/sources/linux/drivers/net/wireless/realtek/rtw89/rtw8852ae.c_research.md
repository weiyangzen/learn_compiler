# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852ae.c

## Purpose

`rtw8852ae.c` is the PCIe bus binding module for Realtek RTL8852AE devices. It declares PCI-specific HCI parameters, associates PCI device IDs with `rtw8852a_chip_info`, and registers a `pci_driver` that uses the common rtw89 PCI probe/remove/error-handling paths.

## Important APIs and Data Structures

`rtw8852a_pci_info` is a `struct rtw89_pci_info` describing AX PCIe behavior for this chip: generation and ISR definitions, descriptor truncation modes, RXBD mode, tag mode, burst sizes, DMA watchdog intervals, tag count, link-back-control settings, PCIe register addresses, DMA stop/busy registers, RPWM/CPWM/MIT addresses, DMA address setup, BD RAM table, and PCI callback functions.

`rtw89_8852ae_info` is a `struct rtw89_driver_info` that binds the device to `rtw8852a_chip_info` and the PCI info table.

`rtw89_8852ae_id_table` matches Realtek PCI device IDs `0x8852` and `0xa85a`, both carrying `rtw89_8852ae_info` through `driver_data`.

`rtw89_8852ae_driver` is the Linux `pci_driver` with `.probe = rtw89_pci_probe`, `.remove = rtw89_pci_remove`, PM hooks through `rtw89_pm_ops`, and PCI error recovery through `rtw89_pci_err_handler`.

## Control Flow

Module registration is handled by `module_pci_driver(rtw89_8852ae_driver)`. When PCI core matches an ID entry, `rtw89_pci_probe` receives `driver_data`, discovers `rtw89_8852ae_info`, and initializes the generic rtw89 core with RTL8852A chip data plus PCI HCI parameters. Removal and error recovery similarly delegate to common PCI helpers.

## Dependencies

The file includes Linux module and PCI headers, plus local `pci.h`, `reg.h`, and `rtw8852a.h`. It relies on common PCI definitions such as `rtw89_pci_gen_ax`, `rtw89_pci_isr_ax`, `rtw89_pci_ch_dma_addr_set`, `rtw89_bd_ram_table_dual`, and the generic PCI callbacks.

## Integration Points

The key integration point is the `rtw89_driver_info` handoff from PCI ID matching to the common rtw89 PCI probe. The PCI info table maps bus-level register addresses and callback functions into the HCI abstraction used by the core.

The module also integrates with Linux module metadata through `MODULE_DEVICE_TABLE(pci, ...)`, author/description/license metadata, PM ops, and PCI Advanced Error Reporting hooks.

## Risks

Incorrect PCI info fields can break descriptor layout, DMA stop/reset, interrupt masking, RPWM/CPWM power control, or queue resource accounting even though the module still probes.

The device ID table is narrow and explicit. Adding or removing IDs changes which hardware binds to this driver. A wrong `driver_data` pointer would bind hardware to the wrong chip/HCI contract.

## Test and Build Signals

Build signals include successful compilation with PCI support and resolution of `rtw8852a_chip_info` plus all `rtw89_pci_*` symbols. Runtime signals are PCI device binding, probe success, firmware/core initialization, interrupts arriving through the configured ISR callbacks, DMA queue operation, suspend/resume through `rtw89_pm_ops`, and PCI error recovery invoking the common handler.
