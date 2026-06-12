# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-afe-gpio.c

## Purpose
Manages MT8186 audio pinctrl states for ADDA, I2S, TDM, and PCM interfaces. It translates DAI enable/disable requests into named pinctrl state selection.

## Important APIs/Data Structures
- Global `aud_pinctrl` holds the device's pinctrl handle.
- `enum mt8186_afe_gpio` enumerates off/on states for MOSI/MISO clocks and data, I2S0-3, TDM, and PCM.
- `struct audio_gpio_attr` stores each pinctrl state name, lookup readiness, and `pinctrl_state *`.
- `aud_gpios[]` maps enum entries to state names such as `aud_clk_mosi_on`, `aud_gpio_i2s0_off`, and `aud_gpio_tdm_on`.
- `mt8186_afe_gpio_init()` obtains pinctrl, looks up every state, marks prepared states, and initializes DAI pins to off.
- `mt8186_afe_gpio_request()` is the exported request path for DAIs.

## Control Flow
Initialization gets the pinctrl handle and probes every named state. Missing states are debug-logged and left unprepared. It then loops over DAI IDs from ADDA through TDM and requests disabled states for both uplink values. Runtime DAI/DAPM code calls `mt8186_afe_gpio_request()`; the function takes a mutex, selects the proper on/off enum for the DAI and direction, and applies the state through `pinctrl_select_state()`.

## Dependencies
- Linux pinctrl consumer API.
- DAI IDs from `mt8186-afe-common.h`.
- ADDA uses two-step helper paths because playback and capture need separate MOSI and MISO clock/data state changes.

## Integration Points
- ADDA DAPM events call GPIO request on playback/capture power-up and power-down.
- I2S, TDM, and PCM DAI code can use the same request API with their DAI IDs.
- Device tree must provide matching pinctrl state names for the hardware pins actually present on a board.

## Risks
- `aud_pinctrl` and `aud_gpios` are file-global, so multiple MT8186 AFE instances would share state unexpectedly.
- Missing optional pinctrl states fail only when selected, not during init, because lookup failures are debug logs.
- Wrong `uplink` value for ADDA selects MOSI instead of MISO or vice versa.

## Test/Build Signals
- Build signal is successful compilation with pinctrl and exported header declarations.
- Probe signal is successful `devm_pinctrl_get()` and no unexpected missing pinctrl debug logs for required states.
- Runtime signals are correct pin muxing during ADDA/I2S/TDM/PCM stream start and return to off states after stream shutdown.
