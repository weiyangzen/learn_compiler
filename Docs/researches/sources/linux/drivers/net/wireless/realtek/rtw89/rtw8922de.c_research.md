# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8922de.c

## Purpose
This file registers PCIe devices for the Realtek RTL8922D/RTL8922DE 802.11be family. It supplies BE-v1 PCI HCI configuration, normal and VS driver-info records, and PCI IDs for DE variants.

## Important APIs/Data Structures
- `rtw8922d_pci_info`: PCI transport descriptor using BE generation, ISR v1, group BD addressing, RPP v1 format, v3 interrupt helpers, v1 DMA address setup, and a DMA channel mask that excludes odd high/AC queues.
- `rtw89_8922de_vs_info`: driver-info record using `rtw8922d_chip_info` plus `rtw8922de_vs_variant`.
- `rtw89_8922de_info`: normal driver-info record using only `rtw8922d_chip_info`.
- `rtw89_8922de_id_table`: matches Realtek PCI IDs `0x892D`, `0x882D`, and `0x895D`.
- `rtw89_8922de_driver`: Linux PCI driver object using common rtw89 PCI callbacks and BE PM ops.

## Control Flow
`module_pci_driver()` registers the PCI driver. Matching ID `0x892D` or `0x882D` selects the VS variant; ID `0x895D` selects normal chip info. Probe/remove/error handling flow through common rtw89 PCI helpers. Runtime PM is handled by `rtw89_pm_ops_be`.

## Dependencies
The file depends on Linux module/PCI headers, rtw89 `pci.h`, `reg.h`, and `rtw8922d.h`. It consumes exported symbols from `rtw8922d.c`: `rtw8922d_chip_info` and `rtw8922de_vs_variant`.

## Integration Points
This is the PCI bus binding layer for 8922D. It connects Linux device discovery to the shared chip ops, firmware/variant selection, BE-v1 PCI descriptor parsing, DMA channel masks, and PCI interrupt management.

## Risks
The distinction between VS and normal IDs changes firmware selection through the variant override, so PCI ID mapping is operationally significant. Group BD addressing and RPP v1 parsing must match hardware/firmware; otherwise TX/RX completion parsing and DMA queue routing can fail. Incorrect `tx_dma_ch_mask` may make selected queues unusable.

## Test/Build Signals
Build signals include module aliases for `10ec:892d`, `10ec:882d`, and `10ec:895d`, plus clean linkage to 8922D exports. Runtime signals include successful probe for normal and VS IDs, firmware load of the expected variant, valid RX/TX completions with `rtw89_pci_parse_rpp_v1`, interrupt recognition through v3 helpers, and stable suspend/resume.
