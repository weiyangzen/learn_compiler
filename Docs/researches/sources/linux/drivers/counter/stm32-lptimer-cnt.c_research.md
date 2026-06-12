# Research: sources/linux/drivers/counter/stm32-lptimer-cnt.c

## Purpose
This driver exposes the STM32 low-power timer as either a simple edge counter or a quadrature encoder Counter device. It focuses on one count channel with enable, ceiling, function, and action controls, plus suspend/resume handling that preserves the active mode.

## Important APIs/Data Structures
- `struct stm32_lptim_cnt` stores the regmap, clock, ceiling, input polarity, quadrature-mode flag, and enabled state.
- `stm32_lptim_setup()` configures the underlying `CFGR` bits for counter or encoder mode and input polarity.
- `stm32_lptim_set_enable_state()` handles the strict enable sequence, including writing `ARR`/`CMP`, polling for `CMPOK`/`ARROK`, and starting continuous counting.
- There are two static count descriptors: one for encoder-capable instances and one limited to input-1 counting.

## Control Flow
- `stm32_lptim_cnt_probe()` retrieves the parent MFD data, initializes private defaults, chooses the correct count descriptor depending on `has_encoder`, fills the Counter device, and registers via `devm_counter_add()`.
- Function writes are only allowed when the timer is disabled; switching to quadrature mode also forces polarity to both edges.
- Enable writes first verify current hardware enable state, then call `stm32_lptim_setup()` and `stm32_lptim_set_enable_state()` to apply or remove the configuration.
- Action reads/writes are mode-sensitive: in simple counter mode, only input 1 is meaningful and polarity is configurable; in quadrature mode, both inputs are modeled as both-edge triggers.
- Suspend disables an active counter without forgetting that it was active; resume reapplies the default pinctrl state and restarts the previously enabled configuration.

## Dependencies
- Depends on the STM32 LPTIM MFD parent (`<linux/mfd/stm32-lptimer.h>`), regmap access, platform pinctrl PM helpers, and the Counter core.
- Does not implement interrupt-driven events.

## Integration Points
- The parent MFD provides the clock and register map; this child only models the Counter-facing behavior.
- Generic Counter sysfs exposes `enable`, `ceiling`, `function`, and mode-dependent `signal*_action` controls from this file.
- The number of visible signals/count functions changes based on `ddata->has_encoder`.

## Risks
- Several paths call `stm32_lptim_is_enabled()` and treat positive return values as state, not plain success codes; that is correct here but makes the API easy to misuse.
- Configuration is tightly sequenced around hardware constraints on when `ARR` and `CMP` can be written; clock or poll failures leave partially configured state.
- Non-encoder instances still reuse the shared signal array, so userspace must interpret `num_signals` and `num_functions` carefully.

## Test/Build Signals
- Built as a platform driver matched by `compatible = "st,stm32-lptimer-counter"`.
- Runtime signals include a single count with enable/ceiling controls and mode-dependent function visibility.
- PM support is explicit, so suspend/resume is part of the expected validation surface.
