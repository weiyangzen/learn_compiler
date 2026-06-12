# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/reg.h

## Purpose

`reg.h` is the RTL8821AE/RTL8812AE register and bitfield catalog. It assigns symbolic names to MAC, DMA, PCIe, WMAC, security, efuse, USB, baseband, RF-interface, power, interrupt, aggregation, receive-filter, and ODM-related addresses and masks. Driver implementation files use these constants to avoid scattering raw register offsets and bit masks.

## Important APIs and Data Structures

- Top-level register addresses cover hardware blocks from system control (`REG_SYS_ISO_CTRL`, `REG_SYS_FUNC_EN`, `REG_APS_FSMCO`, `REG_RF_CTRL`) through DMA (`REG_RQPN`, `REG_RXDMA_CONTROL`, PCIe descriptor registers), scheduler/queue state, protocol/WMAC, EDCA, beacon/TSF, security CAM, WoWLAN, BT coexistence, USB SIE, and firmware mailboxes.
- Compatibility aliases map legacy names to new addresses, for example `CR9346`, `MSR`, `ISR`, `TSFR`, `MACIDR0`, and `PBP`.
- Efuse/EEPROM constants define content sizes, defaults, channel-plan ids, customer ids, transmit-power offsets, MAC address offsets, board/RF options, and VID/DID fields.
- Power and system bit masks define isolation, function enable, APS FSM, clock, RF control, LDO, XTAL, PLL, firmware download, and system configuration bits.
- Interrupt masks define primary and extended interrupt bits for RX/TX completion, beacon DMA, C2H command, CPWM, errors, overflow, and high-speed GPIO/power events.
- Rate, retry, EDCA, receive-filter, CAM/security, aggregation, and sequence-control masks provide bit layouts used by MAC configuration.
- Baseband/RF register names and masks include RFE pinmux/inversion, IQC registers, TX scale, RF SI/PI controls, HSSI readback masks, CCK/OFDM/HT fields, path selectors, IQ imbalance fields, AGC fields, CFO counters, PSD controls, antenna mapping, and generic byte/word/dword masks.
- `enum AGGRE_SIZE` defines AMPDU aggregation-size enumerators, and `REG_AMPDU_MAX_LENGTH_8812` names the related register.

## Control Flow

The file has no runtime control flow. Its constants are consumed by code such as `phy.c` to build control flow elsewhere. For example, `phy.c` uses `REG_SYS_FUNC_EN`, `FEN_PCIEA`, `FEN_BB_GLB_RSTN`, `REG_RF_CTRL`, and `REG_OPT_CTRL` during BB bring-up; `REG_TXPKT_EMPTY` during 5G band switching; `REG_TRXPTCL_CTL` for bandwidth mode; `REG_CCK_CHECK`, `REG_TXPAUSE`, and many `R*` BB registers during channel/power/calibration operations.

## Dependencies

- The header depends on kernel-style bit macros (`BIT`, `BIT0`, `BIT1`, etc.) and fixed-width integer assumptions from the including driver headers.
- It is included by chip implementation files that provide actual IO helpers; this file only names offsets and masks.
- It must stay synchronized with chip datasheets and generated table files, because table register addresses and handwritten constants refer to the same hardware map.

## Integration Points

- `phy.c` uses this header extensively for PHY, RF, TX power, bandwidth, IQ calibration, and power-state register programming.
- MAC, PCI, efuse, security, RX/TX, interrupt, and power-management files in the same driver family can use the same constants for hardware setup.
- `pwrseq.h` often uses raw offsets rather than these names, but both target the same MAC/PMU register space, so semantic consistency matters.
- ODM constants at the end map dynamic-management algorithms to the 11ac register layout.

## Risks

- This is a high-blast-radius header: changing a value can silently redirect hardware IO across many driver paths.
- Several constants are duplicated or aliased, such as `REG_USB_AGG_TH`, `SCHEDULE_EN`, and default legacy HT power diff definitions. Duplicate equal values are low risk, but inconsistent future edits would be dangerous.
- Many masks have similar names with and without a leading `B` or `BMASK`; using the wrong mask width can overwrite adjacent register fields.
- The file mixes MAC register offsets, BB register addresses, RF masks, efuse offsets, and logical bitmaps. Callers must use the correct access width and register space.
- Some names preserve typos or legacy spelling (`CAM_POLLINIG`, `REG_UN_used_register`), so search-based refactors need care.

## Test/Build Signals

- Build success confirms that all symbols referenced by implementation files remain defined.
- Hardware smoke tests should include firmware load, efuse read, interrupt enable/ack, RX/TX DMA, beacon/TSF operation, security CAM programming, channel/bandwidth changes, and RF/BB calibration.
- Register-level regressions usually surface as failed initialization, transmit queue stalls, missing interrupts, bad receive filtering, wrong TX power, or association failures on specific bands/bandwidths.
