# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/led.h

## Purpose
This header declares the RTL8192CU LED control entry points. It is the local contract between hardware/power logic, HAL registration, and the LED implementation.

## Important APIs/Data Structures
The declarations are `rtl92cu_sw_led_on`, `rtl92cu_sw_led_off`, and `rtl92cu_led_control`. The APIs use `struct ieee80211_hw`, `enum rtl_led_pin`, and `enum led_ctl_mode`; no CU-specific structure is defined here.

## Control Flow
There is no runtime flow in the header. Callers select a LED action or pin state, and `led.c` translates that into policy checks and `REG_LEDCFG2` writes.

## Dependencies
The header relies on surrounding rtlwifi includes for LED enums and `struct ieee80211_hw`. It is included by `led.c`, `hw.c`, `sw.c`, and the CE TRX code path that references LED behavior.

## Integration Points
`sw.c` registers `rtl92cu_led_control` as the HAL LED callback. `hw.c` uses the declared callback path for media and power transitions.

## Risks
Any prototype change must be reflected in the HAL ops table. Since no implementation details are visible here, callers must respect the pin/action enum contracts from shared rtlwifi headers.

## Test/Build Signals
Successful compilation of `led.c`, `hw.c`, and `sw.c` verifies the local interface. Runtime LED behavior during association, disassociation, RF off, and card disable validates the callback integration.
