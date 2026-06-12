# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8922ae.c

## Purpose
This file registers PCIe devices for the Realtek RTL8922A 802.11be family. It provides BE-generation PCI HCI configuration, optional subsystem-ID quirks, normal and VS driver-info records, and the Linux PCI driver object.

## Important APIs/Data Structures
- `rtw8922a_pci_ssid_quirks`: Realtek/Dell subsystem quirk table setting `RTW89_QUIRK_THERMAL_PROT_120C`.
- `rtw8922a_pci_info`: BE PCI transport description with descriptor modes, DMA control registers, interrupt helpers v2, RPWM/CPWM registers, RPP format size, and DMA address setup.
- `rtw89_8922ae_info`: normal PCI binding to `rtw8922a_chip_info`.
- `rtw89_8922ae_vs_info`: VS variant binding to `rtw8922ae_vs_variant`.
- `rtw89_8922ae_id_table`: matches PCI IDs `0x8922` and `0x892B`.

## Control Flow
`module_pci_driver()` registers `rtw89_8922ae_driver`. PCI match data chooses either the normal or VS `rtw89_driver_info`. Probe, remove, and PCI error recovery are delegated to common rtw89 PCI entry points. Runtime PM uses `rtw89_pm_ops_be`, reflecting BE-generation power management.

## Dependencies
The file depends on Linux PCI/module headers, `pci.h`, `reg.h`, and `rtw8922a.h`. It consumes exported symbols from `rtw8922a.c`: `rtw8922a_chip_info` and `rtw8922ae_vs_variant`.

## Integration Points
This is the PCI attachment layer for 8922A. It links Linux PCI IDs to the common chip ops and to BE PCI helpers such as `rtw89_pci_config_intr_mask_v2`, `rtw89_pci_enable_intr_v2`, and `rtw89_pci_ch_dma_addr_set_be`.

## Risks
The BE PCI info must match hardware register layout. Mistakes in DMA busy/stop registers or interrupt helper versions can cause probe failures, resume hangs, or lost interrupts. Variant selection for ID `0x892B` changes firmware minimum/version behavior through `rtw8922ae_vs_variant`, so an incorrect ID mapping can load the wrong firmware constraints.

## Test/Build Signals
Build signals include successful PCI module alias generation for `10ec:8922` and `10ec:892b`, and clean linkage against 8922A chip exports. Runtime signals include successful probe on both normal and VS devices, valid interrupt recognition, stable suspend/resume under `rtw89_pm_ops_be`, and correct application of the Dell thermal-protection quirk when subsystem IDs match.
