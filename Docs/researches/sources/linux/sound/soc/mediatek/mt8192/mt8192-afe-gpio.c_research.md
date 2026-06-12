# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-afe-gpio.c

## Purpose

This file manages MT8192 audio pinctrl states for ADDA, I2S, VOW, TDM, and clock/data pins. It gives DAI modules a single `mt8192_afe_gpio_request()` API for switching pins on or off as DAPM paths power up and down.

## Important APIs/Data Structures

The internal `enum mt8192_afe_gpio` enumerates every on/off pinctrl state used by the audio driver. `struct audio_gpio_attr` stores the state name, preparation flag, and `struct pinctrl_state *`. The `aud_gpios[]` table maps enum values to device-tree pinctrl state names such as `aud_dat_miso_on`, `aud_gpio_i2s0_off`, `vow_clk_miso_on`, and `aud_gpio_tdm_on`.

The public APIs are `mt8192_afe_gpio_init()` and `mt8192_afe_gpio_request()`. A global `aud_pinctrl` stores the pinctrl handle and `gpio_request_mutex` serializes state changes.

## Control Flow

`mt8192_afe_gpio_init()` obtains the pinctrl handle, looks up all named states, marks successful ones as prepared, selects `MT8192_AFE_GPIO_CLK_MOSI_ON`, and initializes ADDA playback/capture pins to off. Missing individual states are logged at debug level and left unprepared.

`mt8192_afe_gpio_request()` locks the mutex, switches on the requested DAI ID, and selects the appropriate on/off state. ADDA and ADDA_CH34 split uplink and downlink through helper functions. I2S ports use their matching I2S state. TDM toggles the TDM state. VOW toggles both clock and data states. Invalid DAI IDs return `-EINVAL`.

## Dependencies

The file depends on Linux pinctrl consumer APIs, `struct device`, DAI IDs from `mt8192-afe-common.h`, and the public prototype header `mt8192-afe-gpio.h`.

## Integration Points

ADDA, I2S, and TDM DAPM events call `mt8192_afe_gpio_request()` when widgets power on or off. Platform probe is expected to call `mt8192_afe_gpio_init()` before those paths are used. Device-tree pinctrl state names must match `aud_gpios[]`.

## Risks

`mt8192_afe_gpio_request()` ignores return values from most `mt8192_afe_gpio_select()` calls and returns success after a valid DAI switch, so missing or failed pinctrl states can be logged without propagating an error to the caller. The global `aud_pinctrl` and `aud_gpios[]` state assume one active audio pinctrl context, which may be fragile for multiple device instances. Missing optional pinctrl states are tolerated at init but fail later when selected.

## Test/Build Signals

Build validation checks enum and DAI ID coverage. Runtime validation should confirm `mt8192_afe_gpio_init()` finds the pinctrl handle, expected state names are prepared, and no `not prepared` warnings appear when ADDA, I2S, TDM, or VOW streams are started and stopped.
