# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-afe-gpio.h

## Purpose

This header exposes the MT8192 audio GPIO/pinctrl interface to the platform and DAI implementation files without exposing the internal pinctrl state table.

## Important APIs/Data Structures

The header forward-declares `struct device` and declares two public functions:

- `mt8192_afe_gpio_init(struct device *dev)` initializes the audio pinctrl handle and looks up all MT8192 audio pin states.
- `mt8192_afe_gpio_request(struct device *dev, bool enable, int dai, int uplink)` selects the on/off pin state for a DAI, with `uplink` distinguishing capture and playback directions for ADDA-style interfaces.

No data structures are exported; the implementation keeps pinctrl state names and mutex handling private.

## Control Flow

The header has no runtime flow. It establishes the call sequence used by the driver: initialize GPIO state during platform setup, then request or release pins from DAPM events as individual DAI paths power on and off.

## Dependencies

The prototypes depend on `bool` being visible through normal kernel include order in C files that include this header. Callers need DAI IDs from `mt8192-afe-common.h` to supply the `dai` argument correctly.

## Integration Points

`mt8192-dai-adda.c`, `mt8192-dai-i2s.c`, and `mt8192-dai-tdm.c` include this header to toggle pins around stream path activation. `mt8192-afe-pcm.c` includes it for platform-level integration with the rest of the AFE driver.

## Risks

The function signature uses plain `int` values for `dai` and `uplink`, so the compiler cannot enforce valid DAI IDs or direction semantics. Because the implementation does not expose which DAIs are supported, callers must stay synchronized with the switch statement in `mt8192-afe-gpio.c`.

## Test/Build Signals

Compilation confirms the prototypes match the implementation. Runtime signals are indirect: no pinctrl lookup failures during init and no invalid DAI warnings or unprepared-state warnings during ADDA, I2S, VOW, or TDM DAPM transitions.
