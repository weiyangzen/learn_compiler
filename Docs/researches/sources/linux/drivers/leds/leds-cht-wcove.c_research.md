# Research: sources/linux/drivers/leds/leds-cht-wcove.c

## Purpose
This platform driver controls Intel Cherry Trail Whiskey Cove PMIC LEDs. It exposes two LEDs with brightness, hardware blink, and pattern support, preserving PMIC state across removal and suspend.

## Important APIs/Data Structures
`struct cht_wc_led_regs` describes per-LED control/FSM/PWM register addresses. `struct cht_wc_led_saved_regs` stores register snapshots. `struct cht_wc_led` embeds a classdev, register descriptor, regmap, mutex, and saved state. `struct cht_wc_leds` owns both LEDs and LED1 initial state.

## Control Flow
Probe obtains the parent `intel_soc_pmic` regmap, saves LED1 initial registers, assigns default charging triggers depending on battery hardware, initializes per-LED callbacks, and registers both LEDs. Brightness writes disable hardware effects as needed, update PWM, and toggle control bits. Blink and pattern callbacks map supported periods to PMIC frequency/effect fields. Remove/shutdown restores saved registers or disables outputs; PM callbacks save and restore state.

## Dependencies
It depends on the Intel SoC PMIC MFD, platform bus, regmap, LED class, PM sleep support, mutexes, and suspend helpers.

## Integration Points
The PMIC MFD instantiates this platform device. LED1 integrates with battery charging triggers through default trigger names. User space can use brightness, trigger blink, or pattern APIs.

## Risks
LED1 control may otherwise remain permanent, so restore-on-remove is important. Pattern support accepts only a narrow two-step shape and fixed periods. Battery-trigger name selection is board-dependent.

## Test/Build Signals
Build with Intel PMIC, regmap, PM, and LED class. Runtime checks include register save/restore, brightness get/set, supported and rejected blink periods, pattern_set/clear, suspend/resume state retention, and shutdown behavior.
