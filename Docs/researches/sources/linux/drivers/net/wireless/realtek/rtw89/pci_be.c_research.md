# Research: sources/linux/drivers/net/wireless/realtek/rtw89/pci_be.c

## Purpose

`pci_be.c` implements PCIe generation-specific operations for rtw89 BE-family chips. It plugs into the shared PCI host-interface code in `pci.c` through `struct rtw89_pci_gen_def`, BE ISR definitions, BE PM operations, and the exported `rtw89_pci_ltr_set_v2()` helper.

The file focuses on BE register layouts and behavior: ASPM/CLKREQ/L1SS setup, IO recovery watchdogs, HAXI/WPDMA/TRX DMA control, BDRAM reset, BD index clearing, BE PCIe mode programming, SER PL1 setup, LTR, interrupt mitigation, LV1 recovery, EQ-disable workaround, and suspend/resume adjustments.

## Important APIs and Data Structures

The primary exported objects are `rtw89_pm_ops_be`, `rtw89_pci_isr_be`, `rtw89_pci_isr_be_v1`, and `rtw89_pci_gen_be`. `rtw89_pci_ltr_set_v2()` is also exported for chip PCI descriptors that select the BE LTR programming sequence.

`rtw89_pci_gen_be` fills the generation callback table declared in `pci.h`: BE MAC pre-init/pre-deinit/post-init, index clearing, BDRAM reset, LV1 recovery DMA stop/start, TX DMA channel control, firmware-channel control, TXDMA idle polling, ASPM/CLKREQ/L1SS control, EQ disable, and wake control.

`rtw89_pci_isr_be` and `_be_v1` describe BE interrupt bits that the shared interrupt thread in `pci.c` should treat as RDU, halt C2H, watchdog timeout, SPS/OCP, RPQ clear, and RXQ clear events. `_be_v1` adds SPS/SPSANA OCP handling and uses a newer RDU bit layout.

Local helpers operate on BE register constants from `pci.h` and `reg.h`. `rtw89_pci_ctrl_trxdma_pcie_be()` uses `enum mac_ax_pcie_func_ctrl` values to enable, disable, or ignore TXDMA/RXDMA/AXI master fields. `rtw89_pci_set_io_rcy_be()` consumes `rtwdev->pci_info->io_rcy_en` and `io_rcy_tmr` to program BE watchdog timers or disable watchdog blocks.

The file has a small local `enum pcie_rxbd_mode` with BE hardware values for normal/separate/extended RXBD mode, used by `rtw89_pci_mode_op_be()`.

## Control Flow

BE MAC pre-init starts in `rtw89_pci_ops_mac_pre_init_be()`. It programs IO recovery, asserts PCIe wake control, stops WPDMA and TRX/IO DMA, clears all BD indexes, polls all DMA idle, programs BE PCI mode, resets shared TRX rings through `rtw89_pci_ops_reset()`, resets BDRAM, applies debounce/LDO/PCIe/SER settings, disables normal TX channels while enabling the firmware command channel, and then enables TX/RX/IO DMA.

BE MAC pre-deinit in `rtw89_pci_ops_mac_pre_deinit_be()` clears wake control, checks WLMAC power state, and if powered disables TRX/IO DMA and clears indexes. MAC post-init in `rtw89_pci_ops_mac_post_init_be()` enables LTR via `info->ltr_set`, enables IO while leaving TX/RX unchanged, enables WPDMA, normal TX channels, firmware channel, and RX interrupt mitigation.

DMA control is split by hardware blocks. `rtw89_pci_ctrl_wpdma_pcie_be()` toggles WPDMA stop. `rtw89_pci_ctrl_trxdma_pcie_be()` updates TXDMA, RXDMA, and AXI master stop bits in `R_BE_HAXI_INIT_CFG1`; for RTL8922A it also adjusts HAXI master watchdog timeout selection when IO is enabled. `rtw89_pci_ctrl_txdma_ch_be()` masks unsupported channels from `info->dma_stop1.mask`, forces channels 13 and 14 stopped, and toggles normal channels 0-11. `rtw89_pci_ctrl_txdma_fw_ch_be()` toggles channel 12.

Mode programming in `rtw89_pci_mode_op_be()` reads HAXI init/append/exp control registers, handles RTL8922A separate RXBD append length behavior, writes configured TX/RX burst sizes, multi-tag count, and WD DMA idle/active intervals, then commits the registers.

SER setup in `rtw89_pci_ser_setting_be()` branches by chip and cut. RTL8922A CAV/CBV disables PL1 SER and configures masks differently from CCV/default, which clears ISR state, configures timer units, enables PL1 SER, and selects interrupt masks. RTL8922D uses a separate path that toggles SER debug flush reset, clears/enables PHY error flags through RAC direct offsets, clears PL1 ISR, programs masks including LTSSM unstable, enables PL1 SER, and enables SER detection for CID7090.

LTR programming in `rtw89_pci_ltr_set_v2()` validates that several BE LTR registers are not dead/error values, toggles LTR decision and hardware enable bits based on `en`, sets spacing, idle timer, CMAC RX thresholds, active/idle/disabled indexes, chooses chip-specific latency constants, then writes latency, decision, config, and control registers.

LV1 recovery uses `rtw89_pci_lv1rst_stop_dma_be()` to disable all DMA and poll AXI master idle; on failure it resets HCI DMA TRX through MAC helpers and polls again. `rtw89_pci_lv1rst_start_dma_be()` resets HCI DMA TRX, clears indexes, resets BDRAM, and re-enables all DMA.

Suspend/resume uses BE-specific PM ops. Suspend locks PRST, disables PRST, freezes PCIe register reset, and if PL1 SER is enabled changes the timer unit for WoW and masks a PM master interrupt on RTL8922A. Resume reverses PRST/register freeze, temporarily disables PL1 SER to clear ISR state, restores masks/timer, clears RTL8922D PHY ISR latches, and re-runs `rtw89_pci_basic_cfg(rtwdev, true)`.

## Dependencies

The file includes Linux PCI plus rtw89 `mac.h`, `pci.h`, and `reg.h`. It depends on the shared PCI implementation for ring reset, DMA-all control, basic PCI config, LTR error-value validation, and exported structures. It also depends on MAC-layer helpers such as `rtw89_mac_ctrl_hci_dma_trx()` for recovery fallback.

The behavior depends on chip identity and revision fields from `rtwdev->chip` and `rtwdev->hal`, especially `RTL8922A`, `RTL8922D`, `RTL8922D_CID7090`, and chip cut values `CHIP_CAV`, `CHIP_CBV`, and `CHIP_CCV`.

All register and bit definitions are sourced from `pci.h` and `reg.h`. The file assumes `rtwdev->pci_info` has BE-appropriate DMA busy masks, DMA stop masks, IO recovery settings, and LTR callback selection.

## Integration Points

The shared PCI HCI code calls BE behavior through `rtw89_pci_gen_be` after a chip descriptor selects it. That means probe, IRQ threading, NAPI, TX/RX rings, and resource allocation remain in `pci.c`, while this file supplies the generation-specific register sequencing.

Chip descriptors integrate with `rtw89_pci_ltr_set_v2()`, `rtw89_pci_isr_be` or `_be_v1`, and `rtw89_pci_gen_be`. Linux PCI driver definitions for BE chips can use `rtw89_pm_ops_be` for system suspend/resume.

The BE interrupt definitions integrate with `rtw89_pci_recognize_intrs_v2()` or `_v3()` in `pci.c` through `rtw89_pci_info->recognize_intrs` and `isr_def`, allowing the common interrupt thread to process BE RDU, RPQ/RXQ, halt C2H, watchdog, and OCP events.

## Risks

The BE pre-init sequence is order-sensitive. It stops DMA, clears indexes, resets rings, resets BDRAM, applies power/SER/link settings, selectively enables firmware-channel DMA, and restarts TRX/IO. Reordering can expose stale descriptors to hardware or break firmware download.

Channel masks are chip-dependent. `rtw89_pci_ctrl_txdma_ch_be()` deliberately masks unsupported channels and forces channels 13/14 stopped; an incorrect `info->dma_stop1.mask` can enable nonexistent DMA channels or leave required channels stopped.

Chip/cut conditionals are dense. RTL8922A and RTL8922D use different SER, LDO, L1SS, and EQ behavior, and RTL8922D CID7090 has special L1SS and SER detection paths. Missing a new stepping can leave stale masks or wrong reset behavior.

LTR setup writes many related registers after validating they are not dead values. If a register read returns a real but unexpected value, the function may overwrite it with fixed constants; if a dead-value check is missed elsewhere, subsequent writes may happen while the device is inaccessible.

`rtw89_pci_clkreq_set_be()` clears `B_BE_CLK_PM_EN` through `R_AX_L1_CLK_CTRL` in the disable branch while the enable branch uses `R_BE_L1_CLK_CTRL`. This may be intentional aliasing from the shared header, but it is a review hotspot because it crosses AX/BE register naming.

The EQ-disable workaround directly manipulates PHY/RAC analog registers while temporarily disabling ASPM. It is limited to RTL8922A, but failures here can affect PCIe link stability.

## Test and Build Signals

Build signals include successful resolution of exported BE PM, ISR, generation, and LTR symbols declared in `pci.h`. Chip-specific PCI descriptors should compile when referencing `rtw89_pci_gen_be`, `rtw89_pci_isr_be` or `_be_v1`, and `rtw89_pci_ltr_set_v2`.

Runtime bring-up signals include successful BE MAC pre-init without "poll pcie dma all idle" or "pcie rst bdram" errors, successful LTR enable in post-init, firmware command DMA over channel 12, normal TX/RX after WPDMA and TX channels are enabled, and no PL1 SER clear polling failures.

Power-management validation should cover suspend/resume on RTL8922A and RTL8922D, including PL1 SER timer restoration, PHY ISR clearing on RTL8922D, and `rtw89_pci_basic_cfg()` reapplication. Recovery validation should exercise LV1 stop/start DMA paths and confirm that DMA idle polling recovers after the fallback HCI DMA reset.
