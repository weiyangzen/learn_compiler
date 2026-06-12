# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_hal.h

## Purpose

`phy_hal.h` is the public PHY hardware-abstraction header consumed by higher layers of the `brcmsmac` driver. It defines radio identification constants, calibration and mute/hold reason codes, transmit power units and limits, public transmit-power data structures, shared attach parameters, and the exported `wlc_phy_*` API used outside the private PHY implementation.

This file intentionally exposes a narrow view: callers can attach/detach PHY instances, initialize and update hardware state, set channels and bandwidth, read RSSI/noise status, control transmit power and antenna chains, and trigger calibration without knowing the full private `struct brcms_phy` layout.

## Important APIs/Data Structures

- Radio ID/IDCODE constants define supported radio identities: `NORADIO`, `BCM2055`, `BCM2056`, `BCM2057`, and `BCM2064`, plus masks/shifts for extracting ID, revision, manufacturer, and version fields.
- Calibration constants include `PHY_PERICAL_DRIVERUP`, `PHY_PERICAL_WATCHDOG`, `PHY_PERICAL_PHYINIT`, association/start reasons, channel/full-cal reasons, and mode constants such as `PHY_PERICAL_DISABLE`, `PHY_PERICAL_SPHASE`, `PHY_PERICAL_MPHASE`, and `PHY_PERICAL_MANUAL`.
- Hold/mute bits include `PHY_HOLD_FOR_ASSOC`, `PHY_HOLD_FOR_SCAN`, `PHY_HOLD_FOR_RM`, `PHY_HOLD_FOR_PLT`, `PHY_HOLD_FOR_MUTE`, `PHY_HOLD_FOR_NOT_ASSOC`, `PHY_MUTE_FOR_PREISM`, and `PHY_MUTE_ALL`.
- Noise and transmit-power constants include fixed noise defaults for generic/NPHY/LCNPHY paths, `BRCMS_TXPWR_DB_FACTOR`, and `BRCMS_TXPWR_MAX`.
- `struct txpwr_limits` groups regulatory/channel power limits by rate family: CCK, OFDM, OFDM CDD, 40 MHz OFDM, MCS 20/40 SISO/CDD/STBC/MIMO, and MCS32.
- `struct tx_power` is a report structure containing flags, chanspecs, AP constraints, antenna gain, RF core count, estimated output power, max target power, and user/regulatory/board/target per-rate arrays.
- `struct brcms_chanvec` is a channel bitmap over `MAXCHANNEL / NBBY`.
- `struct shared_phy_params` is the public construction input for `wlc_phy_shared_attach()`, carrying bus/chip/core/SROM/board identity and the `phy_shim_info` bridge.
- The exported API covers lifecycle (`wlc_phy_shared_attach`, `wlc_phy_attach`, `wlc_phy_detach`), identity (`wlc_phy_get_phyversion`, `wlc_phy_get_encore`, `wlc_phy_get_coreflags`), state updates, initialization, channeling, RSSI/noise/BIST, radio/anacore control, transmit power, chain setup, and calibration.

## Control Flow

This header does not implement control flow, but it defines the call graph contract used by higher layers. Typical usage starts by filling `struct shared_phy_params`, calling `wlc_phy_shared_attach()`, then calling `wlc_phy_attach()` per band/core. The returned `struct brcms_phy_pub *` is passed to all later API calls.

Driver-up or channel-change flow calls `wlc_phy_init()`, `wlc_phy_cal_init()`, `wlc_phy_chanspec_set()`, and possibly `wlc_phy_cal_perical()`. Watchdog flow calls `wlc_phy_watchdog()`, while interrupt flow calls `wlc_phy_noise_sample_intr()` when background noise sampling completes. Power-management flow calls `wlc_phy_hw_clk_state_upd()`, `wlc_phy_hw_state_upd()`, `wlc_phy_down()`, `wlc_phy_switch_radio()`, and `wlc_phy_anacore()`.

Transmit-power flow is expressed as separate setter and recalculation surfaces. Upper regulatory code supplies a `struct txpwr_limits` to `wlc_phy_txpower_limit_set()` or `wlc_phy_txpower_target_set()`, user limits go through `wlc_phy_txpower_set()`, and current state can be queried with `wlc_phy_txpower_get()` and related report APIs implemented in source files.

## Dependencies

The header includes `brcmu_utils.h`, `brcmu_wifi.h`, and `phy_shim.h`. It forward-declares `struct d11regs` and `struct phy_shim_info`, but the exported declarations also use types from the wider driver stack, including `struct shared_phy`, `struct brcms_phy_pub`, `struct bcma_device`, `struct wiphy`, `struct d11rxhdr`, and rate constants such as `WL_TX_POWER_RATES`.

Because it is a public header, it depends on stable numeric agreements with firmware/shared-memory code and regulatory code. Rate-array sizes must match the internal `TXP_NUM_RATES` mapping from `phy_int.h` and the external `WL_TX_POWER_*` indices.

## Integration Points

The primary integration point is between the MAC/common driver code and private PHY implementation files. `phy_cmn.c` implements most functions declared here, while NPHY/LCNPHY implementation files are reached indirectly from common code. `shared_phy_params::physhim` is the bridge back to MAC services such as timers, shared memory, MAC suspend/resume, and bandwidth updates.

`struct txpwr_limits` and `struct tx_power` integrate PHY logic with regulatory/channel policy and user-visible transmit-power reporting. `struct brcms_chanvec` integrates channel validation with higher-layer channel-management code. The radio ID constants integrate low-level probe results with support checks in `phy_cmn.c`.

## Risks

- The header exposes array layouts for transmit-power limits and reports. Any mismatch with internal rate indices in `phy_int.h` or external `WL_TX_POWER_*` constants can silently corrupt per-rate power policy.
- Constants encode hardware assumptions and firmware/shared-memory contracts. Renumbering hold bits, calibration reasons, or power-control flags would break callers even if compilation succeeds.
- `BRCMS_TXPWR_MAX` is chosen to fit in signed 8-bit storage while representing a high quarter-dBm value. Increasing it without auditing signed fields can overflow.
- Several declarations take opaque public pointers but are implemented using `container_of()` on `pubpi_ro`. Callers must pass only valid pointers returned by attach.
- This file declares APIs implemented across multiple source files. Missing objects in a partial build will produce unresolved references rather than local compile errors.

## Test/Build Signals

The strongest build signal is successful compilation of callers including this header together with `phy_cmn.c`, `phy_lcn.c`, and the NPHY sources. Struct layout drift should be caught where implementation code checks `WL_TX_POWER_RATES` against internal rate counts. Compile errors around `struct bcma_device`, `struct wiphy`, `struct d11rxhdr`, or `WL_TX_POWER_RATES` indicate missing include-order or dependency problems.

Runtime signals for this header's contract are successful attach returning a usable `brcms_phy_pub`, valid PHY/radio version queries, accepted channel and transmit-power calls using the returned pointer, and consistent transmit-power reports whose arrays align with the expected rate families.
