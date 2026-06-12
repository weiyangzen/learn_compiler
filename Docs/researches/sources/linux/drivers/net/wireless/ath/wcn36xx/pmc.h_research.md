# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/pmc.h

## Purpose

`pmc.h` declares the WCN36xx power-management controller interface used by the rest of the driver. It defines the VIF power-state enum and exposes helpers for BMPS entry/exit and firmware null-packet keep-alive setup.

## Important APIs/Data Structures

- `enum wcn36xx_power_state` has two states: `WCN36XX_FULL_POWER` and `WCN36XX_BMPS`.
- `wcn36xx_pmc_enter_bmps_state()` requests entry into beacon-mode power save for a VIF.
- `wcn36xx_pmc_exit_bmps_state()` requests exit from beacon-mode power save for a VIF.
- `wcn36xx_enable_keep_alive_null_packet()` enables keep-alive null packets for a VIF.
- `struct wcn36xx` is forward-declared so callers can include this header without needing the full driver-private definition here.

## Control Flow

This header has no executable control flow. Runtime behavior is provided by `pmc.c`: callers use the declarations to enter BMPS when power save is enabled, exit BMPS when power save is disabled or scanning requires full power, and enable keep-alive after association.

## Dependencies

- Requires `struct ieee80211_vif` to be visible to translation units using these prototypes, typically through `wcn36xx.h` or mac80211 headers.
- The enum is consumed by `struct wcn36xx_vif` state in the broader driver.
- Function definitions live in `pmc.c` and depend on SMD/HAL power-management requests.

## Integration Points

- `main.c` uses these declarations for mac80211 power-save changes and association keep-alive setup.
- SMD firmware power-management code is the lower-level integration beneath the declared functions.
- Driver VIF private state stores `enum wcn36xx_power_state` values to prevent unbalanced BMPS exit requests.

## Risks

- The header exposes a simple two-state model. If firmware or future hardware needs more power states, callers and VIF state transitions will need coordinated updates.
- Because `struct wcn36xx` is forward-declared but `struct ieee80211_vif` is not, include ordering matters unless another included header has already declared the mac80211 type.
- The API returns `int` for all helpers, but callers may ignore failure paths; power-state consistency depends on caller discipline.

## Test/Build Signals

- Build signals: all users compile with the required mac80211 type declarations and link against `pmc.c`.
- Runtime signals: mac80211 power-save toggles call BMPS entry/exit successfully, association calls keep-alive setup, and no unbalanced-exit warnings appear during normal scan/association flows.
