# Research: sources/linux/drivers/net/wireless/realtek/rtw88/ps.h

## Purpose

This header declares the rtw88 power-save interface and constants used for idle power save, leisure power save, deep power-save register handshakes, and LPS eligibility recalculation.

## Important APIs/Data Structures

- `RTW_LPS_THRESHOLD` defines the watchdog traffic threshold used by the core before entering LPS.
- `POWER_MODE_ACK`, `POWER_MODE_PG`, `POWER_TX_WAKE`, and `POWER_MODE_LCLK` are RPWM request bits used by firmware power-mode handshakes.
- `LEAVE_LPS_TRY_CNT` and `LEAVE_LPS_TIMEOUT` bound the firmware leave-LPS confirmation paths.
- Declared functions are `rtw_enter_ips`, `rtw_leave_ips`, `rtw_power_mode_change`, `rtw_enter_lps`, `rtw_leave_lps`, `rtw_leave_lps_deep`, `rtw_get_lps_deep_mode`, and `rtw_recalc_lps`.

## Control Flow

- The header has no runtime flow, but it defines the callable transitions implemented in `ps.c`.
- Core code enters IPS when mac80211 marks the hardware idle, leaves IPS before hardware scan or active use, enters LPS from watchdog idle checks, and leaves LPS before PHY/MAC register access.
- HCI back ends call or support `rtw_power_mode_change()` through their deep power-save operations.

## Dependencies

- Relies on core declarations for `struct rtw_dev`, `struct ieee80211_vif`, and `enum rtw_lps_deep_mode`.
- Uses Linux bit macros and `msecs_to_jiffies()` through the include environment.
- Implemented by `ps.c` and consumed by `main.c`, `pci.c`, and other HCI/mac80211-facing code.

## Integration Points

- `RTW_LPS_THRESHOLD` is consumed by the watchdog in `main.c` to decide whether traffic is low enough for LPS.
- HCI implementations use the power mode bit definitions to coordinate deep PS with firmware and hardware registers.
- mac80211-facing code uses `rtw_recalc_lps()` when VIF topology or PS settings change.

## Risks

- The constants encode firmware-facing protocol bits; changing them breaks RPWM/CPWM power handshakes.
- Timeout values balance responsiveness and firmware latency. Too short creates false failures; too long stalls leave-LPS callers.
- Declarations expose mutex-sensitive APIs, but the locking requirement is documented by implementation assertions rather than by the type system.

## Test/Build Signals

- Build signal: consumers of the PS API should compile cleanly against these prototypes and constants.
- Runtime signal: LPS/IPS transitions in the core watchdog and idle work exercise every declaration here.
- Failure signal: firmware ACK timeouts and leave-LPS warnings from `ps.c` indicate the constants or call ordering may be wrong.
