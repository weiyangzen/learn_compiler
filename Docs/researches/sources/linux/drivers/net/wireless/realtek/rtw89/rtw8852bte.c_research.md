# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852bte.c

## Purpose

`rtw8852bte.c` is the PCI bus registration shim for the RTL8852BE-VT/RTL8852BT PCI variant. It binds PCI device ID `0xb520` to `rtw8852bt_chip_info`, supplies AX-generation PCI HCI parameters, and adds an HP subsystem quirk for 110 C thermal protection.

## Important APIs and Data Structures

- `rtw8852bt_pci_ssid_quirks`: subsystem-ID quirk table with an HP entry using `RTW89_QUIRK_THERMAL_PROT_110C`.
- `rtw8852bt_pci_info`: `struct rtw89_pci_info` describing descriptor modes, tag/burst behavior, DMA stop/busy registers, interrupt callbacks, LTR, RPP parsing, and PCI DMA address table selection.
- `rtw89_8852bte_info`: `struct rtw89_driver_info` connecting `.chip = &rtw8852bt_chip_info` with the PCI bus info.
- `rtw89_8852bte_id_table`: PCI ID table for Realtek vendor ID and device ID `0xb520`.
- `rtw89_8852bte_driver`: `struct pci_driver` named `rtw89_8852bte`, using common rtw89 PCI probe/remove, PM ops, and PCI error handling.

## Control Flow

At module load, `module_pci_driver()` registers the PCI driver. A matching PCI device carries `rtw89_8852bte_info` through `driver_data` into `rtw89_pci_probe`. The common PCI layer then uses `rtw8852bt_chip_info` for chip behavior and `rtw8852bt_pci_info` for HCI setup. Quirk matching can add the thermal-protection quirk for the listed HP subsystem ID.

## Dependencies

Direct dependencies are Linux `module.h` and `pci.h`, plus local `pci.h`, `reg.h`, and `rtw8852bt.h`. Within this work item, `rtw8852bt.h` supplies the chip-info declaration.

## Integration Points

- PCI device matching for device ID `0xb520`.
- `rtw8852bt_chip_info` exported from `rtw8852bt.c`.
- Common PCI transport callbacks for probe/remove, interrupt management, DMA setup, LTR, RPP parsing, PM, and PCI error handling.
- Board-specific subsystem quirk handling through `.ssid_quirks = rtw8852bt_pci_ssid_quirks`.

## Risks

- The PCI info block is very similar to the RTL8852BE block but points at a different chip descriptor; mixing those descriptors would bind the wrong RFK and chip capabilities.
- The SSID quirk is specific to one subsystem tuple. Missing other affected subsystem IDs would leave thermal protection disabled for those boards.
- DMA masks and queue assumptions must match the common PCI layer and `rtw8852bt_chip_info`.
- The module description says 8852BE-VT while the chip object is 8852BT; naming ambiguity can make diagnosis harder if IDs are moved between files.

## Test and Build Signals

- Build should validate the chip-info symbol from `rtw8852bt.c` and all PCI callbacks/register constants.
- Probe of PCI ID `0xb520` should bind `rtw89_8852bte` and load the 8852BT firmware named by the chip descriptor.
- On the HP subsystem tuple, quirk state should include 110 C thermal protection.
- Runtime PCI DMA, interrupts, suspend/resume, and error recovery should behave like the shared PCI path expects.
