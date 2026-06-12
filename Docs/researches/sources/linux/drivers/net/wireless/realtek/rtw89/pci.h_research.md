# Research: sources/linux/drivers/net/wireless/realtek/rtw89/pci.h

## Purpose

`pci.h` is the PCIe host-interface contract for the rtw89 driver. It defines PCIe/MDIO/DBI/register constants, DMA ring limits, descriptor formats, runtime PCI state structures, chip-generation callback tables, exported helper prototypes, and inline dispatch wrappers used by `pci.c`, `pci_be.c`, and chip-specific PCI configuration files.

The header separates generic PCI machinery from chip-specific register choices. Static chip descriptors fill `struct rtw89_pci_info`; shared code then calls through its function pointers and register fields instead of hard-coding one PCIe generation everywhere.

## Important APIs and Data Structures

Register definitions dominate the top half of the file. They cover AX and BE PCIe control/status registers, interrupt masks/status, DMA index and descriptor-base registers, HAXI/PCIE DMA busy bits, MDIO/DBI access windows, LTR/ASPM/L1SS configuration space offsets, RAC analog registers, and BE-specific SER/MIT/LDO/reset control bits. These macros are consumed directly by the PCI implementation files.

The configuration enums encode hardware policy values placed into PCIe registers: PCIe PHY generation, L0/L1/CLK delays, BD truncation mode, RXBD mode, tag mode, TX/RX burst size, WD DMA interval, multi-tag count, link-busy-check timer, PCIe function enable/default/ignore states, IO recovery timers, and interrupt-mask mode.

`struct rtw89_pci_gen_def` is the generation callback vtable. It provides MAC pre-init/pre-deinit/post-init, index clearing, BDRAM reset, LV1 recovery DMA stop/start, TX DMA channel control, firmware-channel control, TXDMA idle polling, ASPM/CLKREQ/L1SS controls, EQ disable, and power-wake hooks.

`struct rtw89_pci_info` is the per-chip PCI descriptor. It combines a generation definition, ISR definition, mode policy, booleans for RX ring behavior and tag validation, descriptor sizing, register/mask fields, DMA address tables, BD RAM table, LTR/address-info/RPP/interrupt callbacks, and optional SSID quirks.

Descriptor and ring data structures define the in-memory contract with hardware:

- `struct rtw89_pci_tx_bd_32`, `struct rtw89_pci_rx_bd_32`, and `struct rtw89_pci_rxbd_info` describe host-owned TX/RX descriptor formats.
- `struct rtw89_pci_tx_addr_info_32` and `_v1` describe DMA address-info records embedded in TX write descriptors.
- `struct rtw89_pci_rpp_fmt` and `_v1` describe release-poll packet formats used to complete TX.
- `struct rtw89_pci_dma_ring`, `struct rtw89_pci_tx_wd_ring`, `struct rtw89_pci_tx_ring`, and `struct rtw89_pci_rx_ring` hold software ring state.
- `struct rtw89_pci` is the per-device PCI private state, including the `pci_dev`, IRQ/TRX locks, running/low-power/recovery flags, DMA rings, H2C queues, interrupt masks, and MMIO mapping.

The exported prototypes expose shared PCI support: probe/remove, basic link config, reset, LTR variants, TX address-info fillers, RPP parsers, DMA control, interrupt mask/recognize/enable variants, and exported PM/error/tables.

Inline wrappers are a major API surface. `rtw89_chip_fill_txaddr_info()`, `rtw89_chip_config_intr_mask()`, `rtw89_chip_enable_intr()`, `rtw89_chip_disable_intr()`, and `rtw89_chip_recognize_intrs()` dispatch through `rtwdev->pci_info`. Generation wrappers such as `rtw89_pci_ops_mac_pre_init()`, `rtw89_pci_clr_idx_all()`, `rtw89_pci_reset_bdram()`, `rtw89_pci_ctrl_txdma_ch()`, `rtw89_pci_poll_txdma_ch_idle()`, `rtw89_pci_disable_eq()`, and `rtw89_pci_power_wake()` dispatch through `info->gen_def`.

## Control Flow

The header does not run by itself, but it shapes control flow in the PCI implementation. Probe chooses `rtwdev->pci_info`; every later operation consults that descriptor for register addresses, masks, callback variants, descriptor interpretation, and chip-generation behavior.

Interrupt-mask state flows through `rtw89_chip_config_intr_mask()`. The requested mode updates `rtwpci->low_power` and `rtwpci->under_recovery`, logs the resulting state, and then calls the selected `info->config_intr_mask()` implementation to fill `rtwpci->ind_intrs`, `halt_c2h_intrs`, and `intrs[]`.

TX descriptor construction flows through `rtw89_chip_fill_txaddr_info()`. Shared TX code calls one inline wrapper, while chip policy selects the legacy or v1 address-info layout.

Interrupt recognition flows through `rtw89_chip_recognize_intrs()`, allowing AX, AX-v1, BE-v2, and BE-v3 register layouts to share the same threaded handler shape in `pci.c`.

Generation-specific MAC bring-up flows through the inline wrappers over `struct rtw89_pci_gen_def`. AX implementations live in `pci.c`; BE implementations live in `pci_be.c`. This keeps common HCI code independent of register-level bring-up differences.

## Dependencies

The header includes `txrx.h` for TX/RX channel counts, descriptors, and SKB callback context used in inline helpers. It expects Linux kernel bitfield helpers and types such as `BIT`, `GENMASK`, `FIELD_PREP`, `__le16`, `__le32`, `dma_addr_t`, `sk_buff`, `sk_buff_head`, `list_head`, `spinlock_t`, and `DECLARE_BITMAP`.

It depends on rtw89 core types that are declared elsewhere: `struct rtw89_dev`, `struct rtw89_chip_info`, `enum rtw89_custid`, `struct rtw89_reg_def`, `struct rtw89_reg2_def`, `struct rtw89_rx_desc_info`, `struct rtw89_tx_skb_data`, and channel enums like `RTW89_TXCH_NUM` and `RTW89_RXCH_NUM`.

The exported declarations depend on definitions in `pci.c` and `pci_be.c`, while chip files depend on this header to build `rtw89_pci_info` instances and PCI ID driver data.

## Integration Points

`pci.c` uses nearly every struct, macro, inline dispatcher, and prototype in this header. `pci_be.c` provides the BE generation and BE PM/ISR definitions declared here. Chip-specific PCI files outside this subset provide `struct rtw89_pci_info` values that reference the exported tables and callbacks declared here.

The Linux PCI driver integration consumes `rtw89_pci_probe()`, `rtw89_pci_remove()`, `rtw89_pm_ops`, `rtw89_pm_ops_be`, and `rtw89_pci_err_handler`. The rtw89 core integration consumes HCI callbacks installed by `pci.c` and the PCI private structures defined here.

The SKB callback helpers integrate with both mac80211 driver data and rtw89 TX/RX code. `RTW89_PCI_TX_SKB_CB()` overlays PCI DMA metadata in the HCI-private portion of rtw89 TX SKB data; `RTW89_PCI_RX_SKB_CB()` overlays RX DMA metadata in `skb->cb`.

## Risks

This header is a hardware contract. Incorrect bit masks, register offsets, enum values, descriptor packing, or ring limits can cause silent MMIO writes to the wrong location, DMA corruption, missed interrupts, or device loss during power transitions.

The inline wrappers assume `rtwdev->pci_info`, `info->gen_def`, and function pointers are valid. A partial chip descriptor will compile but can fault or misconfigure hardware at runtime.

SKB control-block overlays are size-checked with `BUILD_BUG_ON()`, but semantic overlap remains risky. Any future change to `struct rtw89_tx_skb_data`, `ieee80211_tx_info.driver_data`, or PCI private callback structs must preserve these layout assumptions.

Several constants intentionally alias old and new register names, and BE/AX register regions coexist in one header. New code must select the correct generation and revision; using a BE bit on an AX register, or vice versa, may produce hard-to-debug hardware behavior.

The misspelled field names `diliver_skb` and `diliver_desc` are part of the local struct API. Renaming them would require coordinated source updates, while copying the typo into new code may perpetuate readability issues.

## Test and Build Signals

Compile-time signals include successful inclusion by both AX and BE PCI implementation files, no duplicate/missing exported declarations, valid packed descriptor layout, and passing `BUILD_BUG_ON()` checks for SKB callback storage.

Runtime validation comes indirectly through PCI probe, DMA ring allocation/reset, TX/RX traffic, interrupt handling, low-power mode switching, suspend/resume, and SER recovery. Failures often appear as invalid TX/RX descriptor indexes, RPP parsing warnings, RX tag mismatches, DMA busy polling failures, or IRQ masks that never trigger NAPI.

A targeted review signal is matching every `extern` declaration here with exactly one definition in `pci.c` or `pci_be.c`, and matching each chip `rtw89_pci_info` initializer with the register sets and generation callbacks appropriate for that chip.
