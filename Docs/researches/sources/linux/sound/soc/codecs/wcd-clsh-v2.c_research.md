# Research: sources/linux/sound/soc/codecs/wcd-clsh-v2.c

## Purpose

`wcd-clsh-v2.c` implements the Qualcomm WCD93xx Class-H/Class-AB power-mode controller used by codec DAPM events. It sequences the Class-H block, buck regulator, flyback supply, headphone power mode, gain path, and per-output register settings for ear, headphone-left, headphone-right, lineout, and newer AUX paths.

## Important APIs and Data Structures

- `struct wcd_clsh_ctrl` tracks the current state, current mode, user counts for flyback/buck/Class-H clock users, codec version, and target `snd_soc_component`.
- `wcd_clsh_ctrl_alloc()` and `wcd_clsh_ctrl_free()` allocate and release the controller for a codec component.
- `wcd_clsh_ctrl_set_state()` is the exported state-machine entry point for `WCD_CLSH_EVENT_PRE_DAC` enable and `WCD_CLSH_EVENT_POST_PA` disable transitions.
- `wcd_clsh_ctrl_get_state()` returns the last requested state bit.
- `wcd_clsh_set_hph_mode()` directly programs headphone Class-H/Class-AB mode for v2 or v3 register layouts.
- Static helpers split v2 and v3 register programming: buck/flyback enable, flyback current, buck regulator mode, v3 IQ forcing, v2 K1 coefficient programming, and output-specific state handlers.

## Control Flow

Callers allocate a control object with a component and codec version. DAPM output events call `wcd_clsh_ctrl_set_state()` with an output state and mode. The function validates the requested state, maps PRE_DAC to enable and POST_PA to disable, dispatches to `_wcd_clsh_ctrl_set_state()`, then records the requested state and mode.

The dispatcher chooses the state-specific sequence and switches between legacy WCD9335/WCD934x and v3-style WCD937x+ register maps. Enable paths generally set regulator and flyback modes, turn on flyback and buck with hardware delays, optionally enable the Class-H CRC/clock block and RX path Class-H bit, program headphone mode/gain, and adjust K1 or current controls. Disable paths reverse these steps and restore default modes.

## Dependencies

This file depends on ASoC component register helpers, Linux allocation and delay APIs, `wcd9335.h` register address macros for legacy registers, and the public enums/prototypes from `wcd-clsh-v2.h`. It is exported as a GPL module for use by codec drivers.

## Integration Points

- `wcd9335.c` allocates a controller in component probe and invokes it from ear, lineout, and headphone DAC DAPM events.
- Codec drivers pass their version so the shared controller can select legacy or v3 register layouts.
- The controller assumes the caller has already powered the relevant codec component/register bus and is sequencing it from DAPM-safe contexts.

## Risks

- The user counters are manually incremented and decremented without locking; concurrent DAPM transitions on different paths could race if the component does not serialize them externally.
- `wcd_clsh_ctrl_set_state()` stores `ctrl->state = nstate` rather than maintaining a combined active bitmask, so callers that inspect state during overlapping HPHL/HPHR operation can observe only the last requested path.
- Several invalid mode checks only log and return from the state helper, while the public function still updates `ctrl->state` and `ctrl->mode` and returns success.
- Legacy headphone K1 values are hard-coded for an assumed 16-ohm load, so impedance-sensitive behavior is not adaptive in this file.
- Underflow correction is inconsistent: `clsh_users` is clamped, while buck and flyback counters can go negative after imbalanced disable calls.

## Test and Build Signals

Build should validate exported symbols and register macros against `wcd9335.h` and ASoC component APIs. Runtime signals include clean allocation, correct PRE_DAC/POST_PA sequencing for EAR, HPHL, HPHR, LO, and AUX on the relevant codec version, balanced buck/flyback/Class-H user counts, hardware-delay-sensitive pop-free transitions, and expected register restoration after the last user disables a path.
