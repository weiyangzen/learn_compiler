# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-afe-gpio.h

## Purpose
Declares the MT8186 audio GPIO/pinctrl API used by the platform and DAI modules.

## Important APIs/Data Structures
- Forward declaration of `struct mtk_base_afe`.
- `mt8186_afe_gpio_init(struct device *dev)` initializes audio pinctrl states.
- `mt8186_afe_gpio_request(struct device *dev, bool enable, int dai, int uplink)` selects on/off pinctrl state for a DAI and direction.

## Control Flow
This header has no executable flow. It exposes a two-step lifecycle: initialize pinctrl once during device setup, then request per-DAI state changes as DAPM or stream operations enable and disable hardware interfaces.

## Dependencies
- Uses `struct device`, `bool`, and DAI IDs provided by callers through the common MT8186 definitions.
- Must match the implementation in `mt8186-afe-gpio.c`.
- Consumers must pass valid MT8186 DAI IDs and the expected uplink flag semantics.

## Integration Points
- ADDA code uses the request API directly from DAPM power events.
- Other DAI modules can use the same header to control I2S, TDM, or PCM pin states.
- The platform probe path is expected to call initialization before any DAI event can request states.

## Risks
- The API accepts integer DAI IDs, so invalid IDs are caught only at runtime by the implementation.
- The meaning of `uplink` is DAI-specific; only ADDA distinguishes capture and playback pin groups in this implementation.
- If callers skip initialization, runtime requests cannot select prepared pinctrl states.

## Test/Build Signals
- Build signal is agreement between this declaration and implementation.
- Runtime signal is that pinctrl state requests return zero for active board-supported interfaces.
- Board validation should confirm the named pinctrl states in device tree correspond to the DAIs that call this API.
