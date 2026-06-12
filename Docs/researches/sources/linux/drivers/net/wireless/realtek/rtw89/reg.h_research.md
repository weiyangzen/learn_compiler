# Research: sources/linux/drivers/net/wireless/realtek/rtw89/reg.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5e6d37bcd002_0001: lines 1-7054
- chunk_d94a7332f2b4_0002: lines 7055-10717

## Synthesized Findings

### chunk_5e6d37bcd002_0001 lines 1-7054

# Chunk Research: chunk_5e6d37bcd002_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/reg.h`
Line range: 1-7054

## Scope

This chunk is the first 7054 lines of the Realtek rtw89 register-definition header. It contains no executable functions or structs; its public surface is a large macro API of register offsets (`R_AX_*`, `R_BE_*`), bit fields (`B_AX_*`, `B_BE_*`), literal selector values (`MAC_AX_*`, `RTW89_*`, `S_*`, `PRELD_*`, etc.), and composite masks used by the MAC/HCI/SER/power/coexistence code.

The chunk covers the complete legacy AX register-map section from the header guard through AX CMAC end markers, then starts the newer BE register-map section and stops mid-BE protocol aggregation register at `R_BE_AGG_BK_0` line 7054. Lines after 7054 continue the BE PTCL/TMAC/RMAC definitions and are outside this chunk.

## Exposed APIs

- Header guard and licensing: `__RTW89_REG_H__` starts at lines 1-6. There are no includes in this chunk; it assumes Linux bit macros and helpers such as `BIT()`, `GENMASK()`, and `u32_encode_bits()` are visible through including translation units.
- AX system/power/firmware API: low-address `R_AX_*` macros define sys-on, efuse, GPIO, HCI, low-power, scoreboard, PCIE MIO, WCPU firmware download/status, RPWM/CPWM, boot reason, UDM debug, XTAL SI, and power-state registers. Key examples include `R_AX_SYS_PW_CTRL`, `R_AX_WCPU_FW_CTRL`, `R_AX_RPWM`, `R_AX_IC_PWR_STATE`, and their associated bit masks.
- AX HCI/DMAC/DLE API: registers around `0x1000`, `0x8000`, `0x8400`, and `0x8800-0x9fff` define HAXI/USB/PCIe DMA control, latency tolerance reporting, H2C/C2H doorbells, DMAC enables, dispatcher error masks, HCI flow-control page quotas, WDE/PLE buffer engines, WDRLS, BBRPT, CPU IO, MPDU TX/RX, security engine, station scheduler, and TX packet control.
- AX CMAC/TMAC/RMAC API: registers starting at `R_AX_CMAC_REG_START`/`0xC000` expose per-band CMAC enable/clock controls, RF mode, rate masks, scheduler timing, beacon/TSF/MBSSID, protocol/common settings, aggregation, response/TRX protocol, beamforming response, RX filters, address CAM, PPDU stats, RMAC errors, TX power, coexistence, and antenna/path tables. Many have `_C1` aliases for band/MAC1 offsets.
- AX composite masks: macros such as `B_AX_HOST_DISP_IMR_CLR/SET`, `B_AX_WDE_IMR_CLR/SET`, `B_AX_PLE_IMR_CLR/SET`, `B_AX_TXPKTCTL_IMR_*`, `B_AX_RMAC_IMR_*`, and `DEFAULT_AX_RX_FLTR` encode expected driver policies for clearing and enabling interrupt/error bits.
- BE system/DMAC/CMAC API: the second major section starts with `R_BE_SYS_ISO_CTRL` and defines BE power/isolation, efuse, GPIO, HCI, scoreboard, firmware, WDT, AXIDMA, dispatcher, WDE/PLE, WDRLS, BBRPT, CPU IO, MPDU/security/TXPKTCTL, BTC/PTA/power tables, and the beginning of BE CMAC/PTCL definitions through line 7054.
- BE composite masks: BE equivalents such as `B_BE_PL_AXIDMA_IDCT_MSK_CLR/SET`, `B_BE_DISP_*_IMR_CLR/SET`, `B_BE_WDE_ERR_IMR_CLR/SET`, `B_BE_PLE_ERR_IMR_CLR/SET`, `B_BE_SEC_ERROR_IMR_CLR/SET`, `B_BE_CMAC_FUNC_EN_SET`, and `B_BE_CK_EN_SET` are intended as policy bundles for chip-specific init and SER/error handling.

## Control Flow

There is no runtime control flow in this header. The effective control flow is created by call sites that use these macros in register read/write helpers:

- Firmware download and boot paths poll or set `R_AX_WCPU_FW_CTRL`/`R_BE_WCPU_FW_CTRL`, `*_FWDL_*`, `*_H2C_PATH_RDY`, and halt H2C/C2H registers.
- MAC init and reset paths enable blocks through `R_AX_DMAC_FUNC_EN`, `R_AX_CMAC_FUNC_EN`, `R_BE_CMAC_FUNC_EN`, and clock registers, then configure queue quotas and interrupt masks.
- SER/error paths clear and enable interrupt masks using the composite `*_IMR_CLR` and `*_IMR_SET` macros, then read matching `*_ISR`/error-flag registers.
- Per-band code maps `_C1` registers by adding or selecting the MAC1 address variant; code must use the correct AX/BE register family and version suffix.
- RX/TX policy code derives filtering, forwarding, aggregation, beacon timing, PPDU reporting, and power/coexistence behavior by composing these masks into register writes.

## State Modeled

- Hardware power and isolation state: sys power control, LPS/resume, WL/BT power, memory deep-sleep/light-sleep, IC power state, XTAL/PLL, WDT state.
- Firmware/host communication state: WCPU/DCPU download state, H2C/C2H doorbells, scoreboard lines, RPWM/CPWM sequence/state bits, UDM debug counters and halt/error codes.
- DMA and buffer state: HAXI/AXIDMA busy/stop bits, HCI flow-control pages, WDE/PLE quota/page/free-page state, CPU IO packet-id status, release-report queues.
- MAC operating state: CMAC/TMAC/RMAC enable and clock state, RF bandwidth mode, scheduler backoff/SIFS/MU-EDCA, beacon/TSF/DTIM/MBSSID settings, RX filter policy, address/BA CAM control, PPDU/CSI/beamforming report routing.
- Error and recovery state: dispatcher, DLE, WDE/PLE, WDRLS, BBRPT, MPDU, security, TXPKTCTL, scheduler, PHY interface, TMAC/RMAC, AXIDMA, WDT, and CMAC error indicators and masks.
- Coexistence and power-limit state: PTA/GNT control, BT/LTE coexistence, MACID antenna/path/power-limit base addresses, transmit power tables and force controls.

## Dependencies

- Compiler/preprocessor dependencies: all masks rely on `BIT()` and `GENMASK()` definitions; `DEFAULT_AX_RX_FLTR` also relies on `u32_encode_bits()` and a visible `u32` type.
- Driver dependencies: the header is included broadly by rtw89 core, MAC, BE MAC, firmware, PCI/USB, efuse, SER, PHY, debug, coex, and chip files. Observed consumers include `mac.c`, `mac_be.c`, `fw.c`, `core.c`, `ser.c`, `pci*.c`, `usb.c`, and chip-specific files such as `rtw8852*.c` and `rtw8922*.c`.
- Chip-family dependency: AX and BE registers are not interchangeable. AX chips use `R_AX_*` and `B_AX_*`; BE chips use `R_BE_*` and `B_BE_*`, often with widened fields, different offsets, and new bits for 802.11be/EHT, DCPU, MLO, 320 MHz, expanded WDE/PLE queues, and extended coexistence.
- Version dependency: `_V1`, `_V01`, and `_C1` suffixes are semantically important. `_C1` generally names band/MAC1 register addresses; `_V1`/`_V01` select chip-cut or generation-specific bit layout and composite policies.
- Register alias dependency: some offsets are intentionally reused under different names for different interpretations or generations, so call sites must know the active chip generation and register mode before reading or writing.

## Risks

- Macro collisions are easy in this file. Some bit names are redefined or reused across AX/BE families and register interpretations, and suffixes carry critical meaning. A wrong suffix can silently program the wrong bit layout.
- Alias offsets increase review risk: for example, AX HAXI/PCIE debug and AX/BE error/control registers sometimes share addresses with different names. This is normal for hardware maps, but it makes mechanical renames or broad substitutions unsafe.
- Composite masks encode policy, not just hardware layout. Changing one bit in an `*_IMR_SET` or `*_IMR_CLR` macro can alter which hardware errors trigger recovery, logging, or interrupts across multiple chips.
- Many masks use full-width or literal constants (`GENMASK(31, 0)`, `0xFFFFFFFF`, chip-specific magic values). These are hard to validate locally without register documentation or hardware behavior.
- Line-range boundary risk: this chunk stops at line 7054 inside the BE PTCL aggregation/control area. Any conclusions about BE CMAC/PTCL completeness must be merged with the next chunk.
- External macro dependency risk: because this header does not include bitops headers itself, standalone parsing or extraction tools must provide definitions for `BIT`, `GENMASK`, `u32`, and `u32_encode_bits`.

## Unresolved Cross-Chunk References

- The BE PTCL section beginning with `R_BE_PTCL_COMMON_SETTING_0` and `R_BE_AGG_BK_0` continues after line 7054; later aggregation, TMAC, RMAC, PHY interface, TX power, and filter definitions are not visible here.
- The file-level `#endif` is outside this chunk, so this report does not cover the complete header shape.
- Consumers determine which composite mask variant is selected for each chip. This chunk shows the variants but not the complete chip ops tables or runtime branching that choose them.
- Firmware command semantics behind scoreboard, halt, UDM, H2C/C2H, RPWM/CPWM, and WCPU/DCPU status bits are only named here; their full protocol interpretation is in firmware/MAC code and possibly later docs.
- Hardware meaning for magic constants such as preload entry counts, timing constants, power-table ranges, coexistence parameters, and filter forwarding patterns requires cross-reference with chip-specific init tables and Realtek register documentation.


### chunk_d94a7332f2b4_0002 lines 7055-10717

# Chunk Research: chunk_d94a7332f2b4_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/reg.h`  
Line range: 7055-10717

## Scope Summary

This chunk is the final large slice of the Realtek `rtw89` register-definition header. It is preprocessor data only: register offsets, bit masks, field masks, small literal configuration values, composite masks, and the closing `#endif`. There are no functions, structs, enums, or runtime statements.

The range starts in the middle of a BE protocol-control register bitfield at line 7055, continues through BE-generation CMAC/PTCL/RX/response/tx-power definitions, then switches into RF register definitions (`RR_*`) and a broad PHY/BB register map (`R_*`/`B_*`) for channel control, calibration, TSSI, DPK/IQK, DACK, BE4 variants, and WiFi CPU watchdog local-domain registers. Many registers have paired channel-1 or path-1 variants using `_C1`, `P1`, `S1`, `PATH1`, or `_BE4` suffixes.

## APIs and Entry Points

The exposed API is the macro namespace consumed by the rest of `rtw89`:

- `R_BE_*` macros define BE-generation MAC/PTCL/RX/RESP/TX power register addresses, often paired with `R_BE_*_C1` addresses for CMAC1.
- `B_BE_*` macros define `BIT()` or `GENMASK()` field masks used with register helpers such as `rtw89_write32_set()`, `rtw89_write32_mask()`, `rtw89_read32_mask()`, and chip table initializers.
- Composite interrupt masks such as `B_BE_PTCL_IMR0_CLR`, `B_BE_PTCL_IMR1_SET`, `B_BE_RX_ERROR_FLAG_IMR_SET`, `B_BE_TX_ERROR_FLAG_IMR_CLR`, `B_BE_RESP_IMR_SET`, and `B_BE_PHYINFO_ERR_IMR_V1_CLR` are intended for chip error-mask tables.
- Response-policy composites `RESP_ACK_CFG_BE`, `RESP_RTS_CFG_BE`, `RESP_RTS_PUNC_CFG_BE`, `RESP_NORMAL_CFG_BE`, and `RESP_NORMAL_PUNC_CFG_BE` bundle CCA, EDCCA, NAV, BTCCA, and puncturing checks for WMAC response setup.
- `R_BE_PWR_*` macros expose BE TX power, by-rate, limit, RU-limit, FTM, MACID, and coexistence power-control ranges. `R_BE_PWR_BY_RATE`, `R_BE_PWR_BY_RATE_MAX`, and `R_BE_PWR_BY_RATE_END` are range sentinels used by PHY/debug code.
- `RR_*` macros describe RF-register addresses and fields. Key public families include RF mode/state (`RR_MOD`, `RR_MODOPT`), channel/band/bandwidth programming (`RR_CFGCH`, `RR_CFGCH_V1`, `RR_CFGCH_BAND*`, `RR_CFGCH_BW*`, `RR_CFGCH_CH`), LUT access, TX/RX gain, LOK, DCK, IQK/DPK, PLL, and calibration status fields.
- PHY/BB `R_*`/`B_*` macros cover PMAC, CCX/NHM/IFS counters, EDCCA reports, channel-info bitmaps, RF SI/HWSI access, per-path RF mode and RX/TX clocking, AGC/LNA/TIA/RXB initial indices, CFO/DCFO compensation, channel bandwidth and antenna selection, TSSI/DPD/DACK/IQK/DPK calibration, and BE4-specific register relocations.
- The final `R_AX_WDT_CTRL` and `R_AX_WDT_STATUS` WiFi CPU local-domain macros expose watchdog enable, clear, count, and IO-hang interrupt bits.

Concrete consumers visible outside this header include `mac_be.c` response configuration, `phy_be.c` BE power tables, `debug.c` TX power dumps, `rtw8922a.c`/`rtw8922d.c` interrupt-mask tables and chip register descriptors, and multiple RFK files that read/write `RR_CFGCH`.

## Control Flow

There is no direct control flow. The practical flow is compile-time substitution into register-access code:

1. Chip-specific code includes `reg.h` and selects symbolic register addresses and masks for a chip generation.
2. Runtime register helpers apply masks to hardware MMIO or RF-register accesses. For example, chip code composes RF channel settings with `RR_CFGCH_*` fields, while BE MAC code writes response filter registers with `RESP_*_CFG_BE`.
3. Error/interrupt initialization tables pair an address with a clear mask and set mask. For example `rtw8922a.c` and `rtw8922d.c` list `R_BE_RESP_IMR`, `R_BE_RX_ERROR_FLAG_IMR`, `R_BE_TX_ERROR_FLAG_IMR`, `R_BE_RX_ERROR_FLAG_IMR_1`, `R_BE_PTCL_IMR*`, and `R_BE_PHYINFO_ERR_IMR_V1` with composites from this chunk.
4. PHY and debug code treat some address macros as contiguous ranges, especially BE TX power by-rate and limit ranges, and iterate over them in 4-byte steps.

The source ordering also conveys hardware grouping: PTCL registers first, then RX/TX error flags, WMAC response and receive-filter controls, response-engine interrupt masks, BE TX power control, CMAC1 bounds, RF registers, baseband/PHY registers, BE4 relocated PHY blocks, and finally local-domain watchdog registers.

## State and Data Structures

This chunk defines constants, not storage. The hardware state represented by those constants includes:

- Protocol and aggregation state: TB PPDU controls, AMPDU aggregation/time limits, SIFS and rate checks, preload controls, BT platform grants, BSS color, TX continuation selection, and PTCL debug/interrupt status.
- RX/TX error state: RX/TX RU FSM hang flags, zero-length flags, CSI/RXSTS/TXRPT/F2PCMD errors, PLE FSM hang flags, and paired IMR masks.
- WMAC response state: ACK/BA/RTS/MURTS/other response checks, response reference rate, SIFS, LDPC/SGI/STBC, CSI report generation, BFmee options, FTM/CSI/MIMO/RXTB/TXPLCP/TXCTL/MACTX error indication.
- Receive filtering and CAM state: RCR controls, PLCP header filters, RX gating, sniffer/filter acceptance masks, address CAM search/reset, BA CAM reset/template controls, PPDU stat reporting, spatial reuse, BSSID/partial AID/BSS color matching, CSI report options, and beacon PS report fields.
- TX power state: BE power reference, offset limit, by-rate, RU limit, forced MACID/COEX/BT control, FTM power, and chip-specific IMR/error flags.
- RF state: RF mode, TX/RX path selection, LO/PLL, channel/bandwidth, TX/RX gain stages, LUT programming, DCK/IQK/DPK/LOK calibration controls, RF power bits, and report/status fields.
- PHY/BB state: clock/reset controls, channel-info and PHY-status bitmaps, PMAC TX/RX, CCX/NHM/IFS measurements, EDCCA reports, PMAC grants, RFE/antenna selection, AGC/LNA/TIA/RXB settings, notch/5M detection, spatial reuse/PD thresholds, bandwidth/primary-channel/antenna layout, CFO/DCFO, TSSI/DPD/DACK/IQK/DPK calibration, CFR/shaper/coefficients, BE4 QAM/band-edge/OOB compensation, and BE4 DBCC/EMLSR/channel-info/RFSI controls.
- Local CPU watchdog state: watchdog enable/reset behavior, IO-hang interrupt masks, clear bit, count field, and status interrupt bits.

## Dependencies

The macros depend on Linux bitfield helpers `BIT()` and `GENMASK()` being available through the wider header/include chain. Runtime users also rely on kernel field helpers such as `FIELD_PREP()` or local wrappers such as `u32_encode_bits()` when packing values into these masks.

Important cross-file dependencies visible by search:

- `mac_be.c` uses `RESP_ACK_CFG_BE` and `RESP_RTS_CFG_BE` while programming WMAC response behavior.
- `rtw8922a.c` and `rtw8922d.c` consume the BE interrupt/error composite masks in chip initialization tables. `rtw8922d.c` selects `_V1` variants for some masks.
- `phy_be.c` iterates BE power ranges beginning at `R_BE_PWR_BY_RATE` and ending at `R_BE_PWR_BY_RATE_END`; `debug.c` exposes `R_BE_PWR_BY_RATE` to `R_BE_PWR_BY_RATE_MAX`.
- RFK files for `rtw8851b`, `rtw8852a/b/bt/c`, `rtw8922a`, and `rtw8922d` use `RR_CFGCH`/`RR_CFGCH_V1` and its band/channel/bandwidth masks for RF channel setup and calibration save/restore.
- Chip descriptor files use per-path PAGC/UGC follow registers such as `R_PATH0_P20_FOLLOW_BY_PAGCUGC`, `_V1`, `_V2`, `_V3`, and `_BE4`.

## Risks and Edge Cases

- The chunk starts at line 7055 in the middle of a register's bit definitions; the register name and upper bits are in the previous chunk. Any merged explanation must connect this tail to the preceding `B_BE_*` fields.
- Some composite names appear inconsistent with their target register: `B_BE_TX_ERROR_FLAG_IMR_1_CLR` and `_SET` are built from `B_BE_RX_RU8_*_IMR` fields and are used with `R_BE_RX_ERROR_FLAG_IMR_1`. This may be an existing naming typo, but consumers depend on the exact macro names.
- There is a visible typo in `B_BE_PLCP_CLOSE_RX_UNSPUUORT`; source compatibility likely requires preserving that spelling.
- `R_BE_TXPWR_ERR_FLAG_C1`/`R_BE_TXPWR_ERR_IMR_C1` use `0x158E4`/`0x158E0`, while nearby `R_BE_C0_TXPWR_IMR_C1` uses `0x168E0`. This may reflect distinct hardware blocks or a suspicious address-family difference that should be verified against vendor tables before changing.
- Some macros intentionally alias the same address with different semantic names, for example `R_SPOOF_CG`/`R_CHINFO_SEG`, `R_P0_RFMODE`/`R_P0_RFMODE_ORI_RX`, `R_TXPATH_SEL`/`R_FORCE_FIR_B`, and several DACK aliases. Code must use masks appropriate to the chosen semantic view.
- Range sentinels such as `R_BE_PWR_BY_RATE_END`, `R_BE_PWR_RULMT_END`, and `R_BE_PWR_LMT_MAX` imply iteration boundaries. Off-by-one mistakes can program unrelated power-limit tables.
- RF masks use 20-bit RF-register semantics in many places, while MAC/BB masks are mostly 32-bit. Mixing `RFREG_MASK`, `MASKDWORD`, `GENMASK()`, and `BIT()` widths can silently corrupt writes if helper APIs are misused.
- BE4 relocated addresses have much larger offsets and `_BE4` suffixes. Accidentally using non-BE4 macros on BE4 chips, or BE4 macros on older chips, can compile cleanly but target the wrong hardware block.
- The final local-domain watchdog addresses are small offsets reused outside the main MAC/BB address space. They likely require a different access base than normal WLAN MAC/PHY registers.

## Unresolved Cross-Chunk References

- Lines before 7055 contain the register macro whose low-half bit fields begin this chunk. The current slice only sees bits 16 down to 0.
- Earlier chunks define the top of `reg.h`, include guards, common AX/BE register families, and helper constants used by consumers of this final slice.
- Field semantics are mostly encoded by names only. Hardware reset values, legal enum values beyond the few literals in this chunk, and access timing requirements must be resolved from chip tables, vendor docs, or the runtime code that writes these registers.
- CMAC0/CMAC1 address-pairing policy is visible but not defined here; the rules for selecting `_C1` addresses live in MAC/chip code.
- Several BE4-specific definitions in this chunk are likely paired with chip-specific tables outside this file. The exact chips and revisions requiring each `_BE4`, `_V1`, `_V2`, or `_V3` variant must be resolved in the per-chip source files.
- The file ends at line 10717 with `#endif`; there is no later chunk for this source file, so any remaining unresolved context is before this chunk or in consumer files rather than subsequent lines of `reg.h`.

