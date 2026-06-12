# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_int.h

## Purpose

`phy_int.h` is the private PHY implementation header for `brcmsmac`. It defines internal constants, macros, calibration modes, table descriptors, shared/common/private PHY state, backend callback hooks, radio table descriptors, and cross-file prototypes for common, NPHY, and LCNPHY implementation code.

Unlike `phy_hal.h`, this header exposes the full internal state used by PHY source files. It is the coupling point that lets `phy_cmn.c`, `phy_lcn.c`, NPHY code, table code, radio code, and calibration code share data structures and helper prototypes.

## Important APIs/Data Structures

- PHY classification macros `ISNPHY(pi)` and `ISLCNPHY(pi)` test `pi->pubpi.phy_type`.
- Numeric/rate constants define internal transmit-power index ranges from `TXP_FIRST_CCK` through `TXP_MCS_32`, with `TXP_NUM_RATES` set to 101.
- Channel and band macros define 2 GHz and 5 GHz grouping, channel frequency helpers, and band ranges used by power limit code.
- Noise constants define moving-window sizes, state bits, fixed offsets, and NPHY/ucode sample log sizes.
- Calibration constants define periodic calibration modes, delay values, multi-phase state logic, and timer periods.
- `struct phy_table_info` and `struct phytbl_info` describe PHY table metadata and read/write requests.
- `struct interference_info`, `struct aci_save_gphy`, `struct lo_complex_abgphy_info`, `struct nphy_iq_comp`, `struct nphy_txpwrindex`, `struct txiqcal_cache`, `struct nphy_pwrctrl`, `struct nphy_txgains`, `struct nphy_noisevar_buf`, `struct rssical_cache`, and `struct lcnphy_cal_results` hold calibration, interference, transmit power, RSSI, and IQ/LO state.
- `struct shared_phy` stores state shared by one or more PHY instances: shim pointer, chip/core/board IDs, timers, clock/up state, antenna chains, RSSI mode, and shared noise window.
- `struct brcms_phy_pub` is the public identity snapshot: PHY type/rev/core count, radio ID/rev/version, core flags, analog rev, and encore flag.
- `struct phy_func_ptr` defines backend callback hooks for init, calibration init, channel set, transmit-power recalc, long training, TX IQ/LO get/set, radio LOFT readout, carrier suppression, RX signal power, and detach.
- `struct brcms_phy` is the central private object. It embeds `pubpi_ro`, points to `shared_phy`, stores callback hooks, carries an LCNPHY union pointer, owns D11 core and linked-list state, and holds extensive common, NPHY, and LCN-relevant runtime/calibration/transmit-power fields.
- `struct radio_regs`, `struct radio_20xx_regs`, and `struct lcnphy_radio_regs` describe register initialization tables.
- Prototypes at the bottom expose common register/table helpers, backend attach/init/channel/calibration functions, LCNPHY functions, NPHY functions, and register table operations.

## Control Flow

This header does not execute code, but it defines how control flows across PHY files. `phy_cmn.c` allocates and initializes `struct brcms_phy`, fills common fields, then delegates to `wlc_phy_attach_nphy()` or `wlc_phy_attach_lcnphy()`. Backend attach code populates `struct phy_func_ptr`; later common operations call those function pointers instead of switching on PHY type everywhere.

Common code updates shared and private fields directly. For example, attach sets `radio_chanspec`, `txpwr_limit`, `tx_user_target`, `min_txpower`, antenna-chain fields, and calibration defaults. LCNPHY code stores its private extension in `pi->u.pi_lcnphy` and writes LCN-specific calibration results there. NPHY code uses the many `nphy_*` fields embedded directly in `struct brcms_phy`.

Register/table helper prototypes define the low-level path. PHY source files call `read_phy_reg()`, `write_phy_reg()`, `read_radio_reg()`, `mod_radio_reg()`, `wlc_phy_write_table()`, and `wlc_phy_read_table()` rather than open-coding bus access.

## Dependencies

`phy_int.h` includes `types.h`, `brcmu_utils.h`, and `brcmu_wifi.h`. It relies on many symbols supplied transitively by other local headers included before or after it in C files, including PHY type/revision macros, chanspec macros, board flags, D11 shared memory offsets, and register constants. It also refers to `struct brcms_phy_lcnphy`, which is supplied by `phy_lcn.h` in source files that need to dereference the LCN extension.

The prototypes depend on other source files in the same PHY subsystem. LCNPHY functions are implemented in `phy_lcn.c`; common helpers are implemented in `phy_cmn.c`; NPHY prototypes are implemented in other NPHY sources in the same directory.

## Integration Points

`struct phy_func_ptr` is the most important integration mechanism. It decouples public/common calls from PHY-specific implementations while keeping a single private object. `struct shared_phy` integrates PHY instances with the MAC shim and board/chip identity. `struct brcms_phy` integrates all calibration, power, noise, channel, and register state across common and backend files.

`struct phytbl_info` is the integration format for PHY table programming across common helpers and LCN/NPHY table users. The rate-index constants integrate with `phy_hal.h` transmit-power structures and external wireless rate constants. The LCNPHY prototypes integrate `phy_cmn.c` watchdog, RSSI, transmit-power, and channel code with the LCN backend.

## Risks

- `struct brcms_phy` is large and shared across many source files. Field changes have broad blast radius and can break implicit assumptions in code that is not type-isolated by a smaller abstraction.
- NPHY state is embedded directly while LCNPHY state is a pointer in a union. Code must test `ISNPHY()`/`ISLCNPHY()` before accessing PHY-specific fields or callbacks.
- Rate index constants must remain synchronized with public transmit-power arrays and firmware expectations. The internal `TXP_NUM_RATES` value underpins loops in common power code.
- Many macros perform arithmetic or bit masking without side-effect protection beyond ordinary macro expansion. Passing expressions with side effects would be unsafe.
- The header declares many cross-file functions but provides no compile-time grouping by backend. Partial builds or missing objects can fail late at link time.
- Several structure fields represent hardware state mirrors. If common and backend code update a hardware register but forget the mirror, later decisions can use stale state.

## Test/Build Signals

Build signals include successful compilation of all PHY source files using this header, no unresolved symbols for declared NPHY/LCN/common functions, and no type mismatch around `struct brcms_phy_lcnphy` or `struct phytbl_info`. A full driver build is important because this private header is intended to be consumed by several translation units at once.

Runtime signals include attach installing the expected callback set, `pubpi_ro` remaining a stable public identity copy, rate loops staying within `TXP_NUM_RATES`, PHY table read/write requests using valid widths and offsets, and calibration/power/noise code accessing only state valid for the active PHY type.
