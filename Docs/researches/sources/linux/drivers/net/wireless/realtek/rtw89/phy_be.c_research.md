# Research: sources/linux/drivers/net/wireless/realtek/rtw89/phy_be.c

## Purpose

This file implements the BE-generation PHY definition for the Realtek `rtw89` driver. It provides BE and BE-v1 register-map tables, PHY0/PHY1 address offsets, BB gain table parsing, RF-NCTL preinitialization, BB-wrapper setup, channel-info setup, and transmit-power programming for power-by-rate, rate offsets, per-channel limits, and RU limits.

## Important APIs/Data Structures

- `rtw89_phy_gen_be` and `rtw89_phy_gen_be_v1` are exported `struct rtw89_phy_gen_def` instances. They wire this file into the generic PHY layer through callback pointers.
- `rtw89_ccx_regs_be`, `rtw89_ccx_regs_be_v1`, `rtw89_physts_regs_be`, `rtw89_physts_regs_be_v1`, `rtw89_cfo_regs_be`, `rtw89_cfo_regs_be_v1`, and `rtw89_bb_wrap_regs_be*` are BE register/mask descriptors consumed by generic code.
- `union rtw89_phy_bb_gain_arg_be` decodes a BB gain table address into type, path, bandwidth, gain-band, and config-type fields.
- `struct rtw89_byr_spec_ent_be` and `rtw89_byr_spec_be[]` describe the rate sections emitted into BE power-by-rate registers.
- `struct rtw89_txpwr_limit_be` and `struct rtw89_txpwr_limit_ru_be`, defined in `phy.h`, are filled and byte-packed into MAC transmit-power register pages.

## Control Flow

- Static register-map descriptors are selected by the exported generation definitions at the end of the file.
- PHY-index address translation uses `rtw89_phy0_phy1_offset_be()` or `_be_v1()` to add a PHY1 offset only for address pages that have duplicated PHY spaces.
- BB gain config enters `rtw89_phy_config_bb_gain_be()`. It validates bandwidth, gain band, RF path, and flow-control markers, then dispatches by `cfg_type` to gain-error, replacement-offset, OP1dB, or direct indexed register-write handling.
- RF-NCTL preinit writes BE or BE-v1 reset/clock/control registers, with additional C1 writes when DBCC is enabled in the older BE path.
- BB-wrapper init starts from `rtw89_phy_bb_wrap_init_be()`, runs MAC0 and optionally MAC1, clears per-MACID power and path tables, resets TPU/rate/offset pages, initializes force-control and FTM registers, applies chip-specific RFSI/QAM/DPD/CIM3K defaults, and configures RTL8922A UL power or RTL8922D bandedge behavior when applicable.
- Channel-info init writes the BE or BE-v1 channel-info control registers through PHY helpers.
- Power-by-rate programming iterates bandwidths up to 320 MHz and NSS values up to 2SS, reads signed per-rate values through `rtw89_phy_read_txpwr_byrate()`, packs four bytes per word, and writes via `rtw89_mac_txpwr_write32()`.
- Limit programming fills a bandwidth-shaped limit struct for each NSS, using center and primary-channel offsets, then serializes the struct into `R_BE_PWR_LMT`. RU-limit programming follows the same pattern into `R_BE_PWR_RU_LMT`.

## Dependencies

- Includes `chan.h`, `debug.h`, `mac.h`, `phy.h`, and `reg.h`.
- Uses PHY and MAC register helpers such as `rtw89_phy_write32_mask()`, `rtw89_phy_write32_idx()`, `rtw89_write32_idx()`, `rtw89_write32_mask()`, `rtw89_mac_reg_by_idx()`, and `rtw89_mac_txpwr_write32()`.
- Reads chip/runtime state from `rtwdev->chip`, `rtwdev->hal`, `rtwdev->efuse`, `rtwdev->bb_gain.be`, `rtwdev->dbcc_en`, and driver flags.
- Relies on channel and power lookup APIs declared in `phy.h`, including `rtw89_mgnt_chan_get()`, `rtw89_phy_read_txpwr_byrate()`, `rtw89_phy_read_txpwr_limit()`, and `rtw89_phy_read_txpwr_limit_ru()`.

## Integration Points

- Generic PHY code calls this file through `rtw89_phy_gen_def` callbacks selected by chip metadata.
- Chip modules that use BE PHY generation import `rtw89_phy_gen_be` or `rtw89_phy_gen_be_v1` through the exported symbols.
- Regulatory and per-channel power tables integrate through the `rtw89_phy_read_txpwr_*` lookup APIs before values are packed into hardware pages.
- MAC/BB wrapper integration is direct: this file writes MAC-indexed BE power-control registers and PHY-indexed CFR/RFSI/bandedge registers.
- DBCC integration appears in BB-wrapper initialization and RF-NCTL preinit, where MAC1/PHY1 programming is conditional.

## Risks

- The power-limit fill routines use arithmetic offsets around center channel. Invalid channel/bandwidth combinations can underflow or point lookups at nonsensical channels.
- `rtw89_phy_set_txpwr_limit_be()` and `rtw89_phy_set_txpwr_limit_ru_be()` depend on exact struct sizes and memory order; the `BUILD_BUG_ON()` checks catch size drift but not semantic field ordering mistakes.
- BB gain table address decoding is packed into `union rtw89_phy_bb_gain_arg_be`; table format changes would silently route data to the wrong arrays unless validation is updated.
- Chip-specific branches for RTL8922A and RTL8922D mean register writes are intentionally asymmetric across BE chips; moving code without preserving those guards can program unsupported registers.
- `rtw89_write_bb_wrap_flush()` performs a read/write flush workaround only for a specific RTL8922D CID and only while running. Incorrect flag or CID state can make hardware updates appear stale.

## Test/Build Signals

- Build signal: exported `rtw89_phy_gen_be*` symbols and callbacks must match declarations in `phy.h`; register and bit names must resolve from `reg.h`.
- Compile-time layout signal: `BUILD_BUG_ON()` validates BE transmit-power page sizes against the constants in `phy.h`.
- Runtime signal: `RTW89_DBG_TXPWR` messages from by-rate, offset, limit, and RU-limit setters indicate that channel-triggered power programming is reaching this file.
- Hardware signal: successful BE bring-up should show BB/RF init, channel-info reporting, stable power tables, and no warnings about unknown BB gain type/config or failed MAC enable checks.
