# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-afe-clk.h

## Purpose

This header declares the MT8365 AFE clock-control interface shared by the PCM core and DAI implementations. It keeps callers independent from the clock source file while exposing clock lookup, rate/parent setup, top clock-gate control, main AFE clock sequencing, EMI hooks, AFE-on control, and APLL tuner helpers.

## Important APIs/Data Structures

- Forward declarations for `struct mtk_base_afe` and `struct clk` avoid including larger headers in every user.
- `mt8365_afe_init_audio_clk()` initializes the platform private clock array.
- `mt8365_afe_disable_clk()`, `mt8365_afe_set_clk_rate()`, and `mt8365_afe_set_clk_parent()` are generic clock helpers.
- `mt8365_afe_enable_top_cg()` and `mt8365_afe_disable_top_cg()` expose shared top clock-gate reference counting.
- `mt8365_afe_enable_main_clk()` and `mt8365_afe_disable_main_clk()` are the standard register-access clock envelope.
- `mt8365_afe_enable_afe_on()` and `mt8365_afe_disable_afe_on()` expose the global AFE-on reference count.
- `mt8365_afe_enable_apll_tuner_cfg()`, `_disable_apll_tuner_cfg()`, `_enable_apll_associated_cfg()`, and `_disable_apll_associated_cfg()` expose APLL-related setup.

## Control Flow

The header has no control flow of its own. It defines the callable sequencing surface: probe initializes clocks first; stream startup/resume code enables main clocks or APLL paths; stream shutdown/suspend code disables the matching resources.

## Dependencies

The declarations depend only on the forward-declared AFE and clock types. Implementations and callers must include the common MT8365 definitions for valid enum values passed as `cg_type` or `apll`.

## Integration Points

- `mt8365-afe-pcm.c` includes this header for probe, FE startup/shutdown, suspend/resume, and register initialization.
- `mt8365-dai-adda.c` and `mt8365-dai-dmic.c` include it for startup/shutdown clock sequencing.
- Other MT8365 DAI objects in the same platform driver can use the same exported helpers without duplicating clock policy.

## Risks

- The API accepts raw `unsigned int` IDs for clock gates and APLL selectors, so type safety depends on callers passing the correct MT8365 enum values.
- The header exposes low-level helpers as well as policy helpers; callers can create imbalanced enable/disable sequences if they mix them incorrectly.
- The include guard name `_MT8365_AFE_UTILS_H_` does not match the file name, which is harmless for compilation but can be confusing in maintenance.

## Test/Build Signals

- Compile coverage verifies that all declared functions are implemented and linked into `snd-soc-mt8365-pcm`.
- Static checks should look for balanced enable/disable use by DAI and PCM paths.
- Runtime clock tests should prefer the policy helpers unless a DAI has a specific reason to manage individual gates or APLLs.
