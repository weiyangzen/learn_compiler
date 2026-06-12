# Research: sources/linux/drivers/net/wireless/ath/ath9k/btcoex.h

## Purpose
`btcoex.h` defines the Bluetooth coexistence contract for ath9k hardware code: GPIO defaults, coexistence timing thresholds, stomp modes, scheme types, MCI/AIC state structures, the main coexistence hardware state, and exported function prototypes.

## Important APIs/Data Structures
- GPIO macros define WLAN active, BT active, and BT priority pins for AR9280/AR9285 and AR9300 families.
- Timing and policy macros include default BT period/duty cycle, BT scan duty cycle, beacon-miss threshold, priority count thresholds, RX wait time, FTP stomp threshold, and HT20/HT40 TX power caps.
- `enum ath_stomp_type` enumerates WLAN-vs-BT priority levels: all, low, none, low-FTP, audio, and max.
- `enum ath_btcoex_scheme` enumerates none, 2-wire, 3-wire, and MCI schemes.
- `struct ath9k_hw_mci`, `struct ath9k_hw_aic`, and `struct ath_btcoex_hw` hold MCI protocol state, AIC calibration state, GPIO assignments, register images, weights, and TX priority overrides.

## Control Flow
- This header has no executable control flow; it provides constants and prototypes consumed by BT coexistence setup and runtime control.
- Compile-time inclusion makes BT coexistence structures part of `struct ath_hw` state through `hw.h`.

## Dependencies
- Includes `hw.h`, so it depends on ath9k hardware types and register-level context.
- Its prototypes correspond to implementations in `btcoex.c`.

## Integration Points
- Used by hardware initialization to choose and configure coexistence scheme.
- `struct ath9k_hw_mci` fields integrate with MCI interrupt/message handling outside the listed files.
- `struct ath9k_hw_aic` stores adaptive interference cancellation state used by Bluetooth interference calibration paths.

## Risks
- Constants encode hardware- and board-specific assumptions; changes can affect GPIO muxing, coexistence timing, and transmit power.
- Structure fields are shared mutable hardware state, so layout or semantic drift can break callers outside this file.
- `ATH_BTCOEX_STOMP_MAX` sizes arrays; enum additions must update all weight and priority users.

## Test/Build Signals
- Header correctness is validated by ath9k hardware builds using BT coexistence.
- Runtime validation comes from coexistence stability, BT/WLAN throughput balance, and absence of GPIO request failures.
