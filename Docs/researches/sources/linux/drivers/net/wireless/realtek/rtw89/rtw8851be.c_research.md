# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8851be.c

## Purpose

`rtw8851be.c` is the PCIe bus binding module for Realtek RTL8851BE devices in the `rtw89` driver family. It does not implement chip algorithms directly. Instead, it describes PCIe DMA/HCI characteristics, associates Realtek PCI device ID `0xb851` with `rtw8851b_chip_info`, and registers a Linux `pci_driver` using common `rtw89` PCI probe/remove/power-management/error handlers.

## Important APIs and Data Structures

The central data object is `rtw8851b_pci_info`, a `static const struct rtw89_pci_info`. It chooses AX-generation PCI definitions (`rtw89_pci_gen_ax`, `rtw89_pci_isr_ax`), TX/RX descriptor modes, burst sizes, DMA watchdog timing, tag count, link-back control, DMA stop/busy register definitions, RPWM/CPWM/MIT register addresses, TX DMA channel mask, descriptor RAM table, and callback functions for LTR, TX address filling, RPP parsing, interrupt masking, interrupt enable/disable, and interrupt recognition.

`rtw89_8851be_info` is a `struct rtw89_driver_info` that binds the bus-specific PCI info to `rtw8851b_chip_info`.

`rtw89_8851be_id_table` is the PCI modalias table. It contains one Realtek vendor/device pair and stores `rtw89_8851be_info` in `driver_data`.

`rtw89_8851be_driver` is the Linux `struct pci_driver` registered by `module_pci_driver()`.

## Control Flow

Module load registers `rtw89_8851be_driver`. When the PCI core finds a matching device, it calls `rtw89_pci_probe`. The common probe path receives the matched `driver_data`, obtains `rtw89_8851be_info`, selects `rtw8851b_chip_info` for chip behavior, and selects `rtw8851b_pci_info` for PCIe HCI behavior.

After probe, PCIe data movement and interrupt handling use the function pointers and register metadata in `rtw8851b_pci_info`. Remove and shutdown-like teardown flow through `rtw89_pci_remove`. Power-management hooks use `rtw89_pm_ops`, and PCIe Advanced Error Reporting/recovery uses `rtw89_pci_err_handler`.

## Dependencies

The file depends on Linux module and PCI APIs through `<linux/module.h>` and `<linux/pci.h>`.

Driver-local dependencies are:

- `pci.h` for `struct rtw89_pci_info` and common PCI callbacks.
- `reg.h` for register addresses and bit masks such as `R_AX_PCIE_INIT_CFG1`, `B_AX_TXHCI_EN`, and DMA stop/busy masks.
- `rtw8851b.h` for the shared RTL8851B chip-info declaration.

The code also depends on common `rtw89` PCI helper symbols such as `rtw89_pci_probe`, `rtw89_pci_remove`, `rtw89_pci_ltr_set`, and descriptor/RPP/interrupt helpers.

## Integration Points

The Linux PCI subsystem integrates through `MODULE_DEVICE_TABLE(pci, ...)`, `struct pci_driver`, and `module_pci_driver()`.

The `rtw89` core integrates through `struct rtw89_driver_info`: `.chip` points to the chip-level RTL8851B implementation, while `.bus.pci` points to this file's PCIe transport description.

PCIe runtime integration is almost entirely table-driven. Register addresses and masks for DMA start/stop, HCI enable bits, queue address setup, RPWM/CPWM, interrupt moderation, and TX DMA channel support are provided here for common PCI code to act on.

## Risks

The PCI info structure is hardware-contract data. Incorrect descriptor mode, DMA channel mask, truncation mode, tag mode, burst size, or stop/busy register mask can produce probe failures, DMA hangs, TX/RX corruption, or interrupts that cannot be acknowledged.

The file sets `tx_dma_ch_mask` to ACH4-ACH7 plus CH10/CH11. If common queue mapping changes without matching this mask, traffic may be routed to unsupported or uninitialized DMA channels.

Several fields are intentionally disabled or zero (`autok_en`, `io_rcy_en`, second stop/busy registers, write-pointer selection, quirks). A future common PCI path must continue to treat zero or NULL fields as valid for this device.

The modalias table contains a single PCI ID. Additional board IDs require explicit additions here or a variant/quirk mechanism elsewhere.

## Test/Build Signals

Build signals include successful compilation with PCI support and no missing initializers for `struct rtw89_pci_info`, `struct rtw89_driver_info`, or `struct pci_driver`.

Probe signals include the kernel binding device `10ec:b851` to `rtw89_8851be`, successful execution of `rtw89_pci_probe`, firmware/chip initialization through `rtw8851b_chip_info`, and working interrupt registration.

Runtime signals should cover PCIe suspend/resume, AER recovery, TX/RX DMA under load, interrupt masking/unmasking, DMA idle polling, and removal/unload. Failures would likely surface as probe errors, DMA timeout logs, MSI/interrupt storms, or no packet movement.
