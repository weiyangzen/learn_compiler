# Research: sources/linux/sound/soc/codecs/wcd-clsh-v2.h

## Purpose

`wcd-clsh-v2.h` declares the public interface and shared constants for the Qualcomm WCD Class-H controller. Codec drivers use it to allocate a controller and request output-specific Class-H/Class-AB power transitions.

## Important APIs and Data Structures

- `enum wcd_clsh_event` defines the two sequencing points: `WCD_CLSH_EVENT_PRE_DAC` for enable and `WCD_CLSH_EVENT_POST_PA` for disable.
- `WCD_CLSH_STATE_*` bit values identify IDLE, EAR, HPHL, HPHR, lineout, and AUX paths.
- `enum wcd_clsh_mode` defines supported Class-H and Class-AB modes, including normal, HiFi, low-power, LoHiFi, ultra-low-power, and no-mode sentinel values.
- `enum wcd_codec_version` lets the implementation select WCD9335/WCD934x legacy programming or WCD937x+ programming.
- `struct wcd_clsh_ctrl` is opaque to callers.
- Public functions allocate/free the controller, get/set state, and set headphone mode.

## Control Flow

The header exposes a small lifecycle: a codec component calls `wcd_clsh_ctrl_alloc()`, then DAPM paths call `wcd_clsh_ctrl_set_state()` around DAC/PA events, optionally call `wcd_clsh_set_hph_mode()`, and finally call `wcd_clsh_ctrl_free()` during component removal. The implementation interprets state and mode values based on the codec version.

## Dependencies

The header includes `<sound/soc.h>` for `struct snd_soc_component` and relies on Linux `BIT()` definitions through included kernel headers in consumers. It is consumed by WCD codec drivers, especially the WCD9335 SLIMbus codec.

## Integration Points

- `wcd-clsh-v2.c` implements all declared functions.
- `wcd9335.c` uses the states and modes in DAPM DAC/PA handlers and exposes an HPH mode control based on `enum wcd_clsh_mode`.
- Newer WCD drivers can share this interface by passing an appropriate `enum wcd_codec_version`.

## Risks

- `WCD_CLSH_STATE_MAX` and `WCD_CLSH_V3_STATE_MAX` encode state-count assumptions separately from the explicit state bits; adding states requires updating both the bit definitions and the max/count macros.
- The state constants are bit masks, but the public setter accepts one state at a time; callers may assume combined masks are supported even though the implementation validates only exact known states.
- No stubs are provided for builds without the implementation, so any consumer must depend on the corresponding object/module.

## Test and Build Signals

Build signals include successful inclusion from codec drivers and exported symbol linkage to `wcd-clsh-v2.c`. Runtime tests should cover each public state and mode combination used by a codec, verify invalid states return `-EINVAL`, and confirm the version argument selects the intended register programming family.
