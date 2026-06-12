# Research: sources/linux/drivers/net/wireless/realtek/rtw89/phy.h

## Purpose

This header is the shared PHY contract for the Realtek `rtw89` wireless driver. It defines PHY register access helpers, rate-adaptation masks, C2H class/function identifiers, PHY status decoding enums, dynamic gain and environmental monitor constants, transmit-power table layouts, RF calibration table formats, and the generation-dispatch interface used by AX and BE PHY implementations.

## Important APIs/Data Structures

- `struct rtw89_phy_gen_def` is the central generation abstraction. It binds per-chip-generation register bases, CCX/PHYSTS/CFO/BB-wrap register maps, PHY0/PHY1 address translation, BB-gain parsing, RF-NCTL preinit, channel-info setup, and transmit-power programming callbacks.
- `struct rtw89_ccx_regs`, `struct rtw89_physts_regs`, `struct rtw89_cfo_regs`, and `struct rtw89_bb_wrap_regs` describe register/mask layouts consumed by generic PHY code without hard-coding each chip generation.
- `struct rtw89_txpwr_limit_ax`, `struct rtw89_txpwr_limit_be`, `struct rtw89_txpwr_limit_ru_ax`, and `struct rtw89_txpwr_limit_ru_be` define packed transmit-power-limit pages. Their page-size macros are build-time contracts with writers in generation implementations.
- `struct rtw89_txpwr_byrate_cfg`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_phy_dig_gain_table`, and `struct rtw89_phy_tssi_dbw_table` model power-by-rate, thermal tracking, DIG gain, and TSSI bandwidth data.
- `struct rtw89_rfk_tbl` plus `RTW89_DECL_RFK_*` macros provide compact RF calibration script entries for RF writes, masked writes, bit set/clear, and delays.
- Inline helpers such as `rtw89_phy_write32()`, `rtw89_phy_read32_mask()`, `rtw89_bbmcu_write32()`, `rtw89_subband_to_gain_band_be()`, and the `rtw89_phy_set_txpwr_*()` wrappers are the main call-facing APIs in this file.

## Control Flow

- PHY register access flows through inline wrappers that add `rtwdev->chip->phy_def->cr_base` before calling lower-level `rtw89_read*()` or `rtw89_write*()` routines.
- Generation-specific operations are dispatched through `rtwdev->chip->phy_def`; inline wrappers call callbacks for RF-NCTL preinit, BB-wrap init, channel-info init, and all transmit-power programming.
- Subband conversion helpers switch on `enum rtw89_subband` and normalize channel geography into gain-offset or BE gain-band enum values.
- RF calibration table setup is declarative: chip files declare arrays with `RTW89_DECL_RFK_*`, wrap them with `RTW89_DECLARE_RFK_TBL()`, and feed them to `rtw89_rfk_parser()` or the conditional parser macro.
- The rest of the header publishes externally implemented flows for RF register IO, BB/RF initialization, rate adaptation, C2H handling, RFK waits, CFO/stat/env tracking, DIG, antenna diversity, BSS color, UL TB control, EDCCA, kpath/synth selection, and NHM.

## Dependencies

- Includes `core.h`, which supplies central driver objects such as `struct rtw89_dev`, chip info, channel descriptions, rate descriptors, RF path enums, and power-factor fields.
- Uses Linux bitfield helpers and kernel types/macros such as `BIT`, `GENMASK`, `GENMASK_ULL`, `FIELD_GET`, `FIELD_PREP`, `clamp_t`, and fixed-width integer types.
- Depends on register access functions declared elsewhere in the driver, including `rtw89_read*()`, `rtw89_write*()`, masked register helpers, and indexed PHY access implementations.
- Its prototypes depend on mac80211/cfg80211 types visible through driver headers, including `struct ieee80211_sta`, `struct ieee80211_vif`, `struct cfg80211_bitrate_mask`, `struct sk_buff`, `struct wiphy`, and `struct wiphy_work`.

## Integration Points

- Chip description structures select `rtw89_phy_gen_ax`, `rtw89_phy_gen_be`, or `rtw89_phy_gen_be_v1`, and generic code reaches generation-specific behavior through that selected `phy_def`.
- `phy_be.c` supplies the BE and BE-v1 `rtw89_phy_gen_def` instances and implements several callbacks declared or wrapped here.
- RFK chip files consume RFK table macros and parser declarations to script calibration register sequences.
- Power programming paths integrate regulatory/channel data through the `rtw89_phy_read_txpwr_byrate()`, `rtw89_phy_read_txpwr_limit()`, and `rtw89_phy_read_txpwr_limit_ru()` APIs.
- C2H enum values provide the firmware-to-host dispatch contract for RA, DM, RFK log/report, and BTC class ranges.

## Risks

- `struct rtw89_phy_gen_def` callback omissions are hazardous: some wrappers call callbacks unconditionally, while only a few check for `NULL`.
- The transmit-power page structs rely on exact packed memory layout when cast to `s8 *` by writers. Adding fields or changing dimensions without updating page-size checks would corrupt register programming.
- Register wrappers silently add `cr_base`; callers must know whether an address is PHY-relative, BBMCU-relative, MAC-indexed, or already absolute.
- The subband conversion defaults map unknown values to 2G, which is robust for buildability but can hide invalid channel classification.
- RFK table macros encode behavior in data. A wrong flag, mask, or delay compiles cleanly and may only fail during calibration on hardware.

## Test/Build Signals

- Build signal: all source files including this header must compile with matching declarations for callback implementations, register helpers, and enum values from `core.h`.
- Build-time layout checks in generation implementations, especially `BUILD_BUG_ON(sizeof(struct rtw89_txpwr_limit_be) != RTW89_TXPWR_LMT_PAGE_SIZE_BE)`, indirectly validate header layout contracts.
- Runtime signal: successful BB/RF initialization, transmit-power programming, RFK completion, C2H PHY handling, and PHY tracking work indicate that the header contracts match implementation expectations.
- Debug signal: `RTW89_DBG_TXPWR`, PHY warnings, and RFK/C2H reports are the likely observable evidence when masks, table dimensions, or generation callbacks drift.
