# Research: sources/linux/include/linux/mfd/arizona/core.h

## Purpose
This header defines the internal MFD core interface for Wolfson/Cirrus Arizona audio devices. It names supported chip types, core supply and clock limits, logical IRQ numbers, the central `struct arizona`, notifier helper, clock helpers, IRQ helpers, and chip-specific patch entry points.

## Important APIs and Data Structures
`enum arizona_type` identifies WM5102, WM5110, WM8997, WM8280, WM8998, WM1814, WM1831, and CS47L24 devices. Master clock indexes are `ARIZONA_MCLK1` and `ARIZONA_MCLK2`, with `ARIZONA_NUM_MCLK` sizing arrays.

Logical IRQ macros define 75 interrupt sources covering GPIOs, jack detect, DSP RAM and DSP IRQs, speaker/headphone protection, mic/headphone detect, write sequencer completion, DRC/ASRC/FLL lock, clock errors, AIF errors, boot completion, DCS completion, ISRC errors, and short-circuit events. `ARIZONA_NUM_IRQ` is the logical count.

`struct arizona` stores shared regmap/device data, type/revision, core regulators, DCVDD state, platform data, root IRQ, IRQ domains/chip data, headphone-detect state, clock lock/refcount, MCLK handles, control-interface error flag, DAPM pointer, TDM format state, DAC compensation state, and a blocking notifier head.

External APIs include `arizona_clk32k_enable()`, `arizona_clk32k_disable()`, `arizona_request_irq()`, `arizona_free_irq()`, `arizona_set_irq_wake()`, and patch functions for supported variants. `arizona_call_notifiers()` invokes the blocking notifier chain.

## Control Flow
The Arizona MFD core initializes regulators, clocks, regmap, IRQ domains, platform data, and variant-specific patches. Child drivers request logical IRQs via `arizona_request_irq()`, call notifier chains for cross-component events, and use `struct arizona` to share clock and audio state.

Clock control is reference-counted through `clk32k_ref` under `clk_lock`. IRQ flow maps logical Arizona IRQs through regmap IRQ chip data and optional always-on-domain data. Patch functions run during initialization to apply variant-specific register sequences.

## Dependencies
The header depends on clk, interrupt, notifier, regmap, regulator consumer, Arizona platform data, mutexes, irq domains, ASoC DAPM forward declarations, and device infrastructure.

## Integration Points
Integration points include MFD core, ASoC codec/DAPM, regulator framework, clock framework, IRQ subsystem, DSP support, jack detection, headphone/microphone detection, speaker protection, and variant-specific patch code.

## Risks
The logical IRQ list is large and chip capabilities vary; child drivers must only request IRQs supported by the active variant and IRQ chip configuration. Shared clock reference counting must remain balanced or audio/jack-detect functions may lose 32 kHz clocking. `struct arizona` exposes many shared mutable fields, so locking discipline matters for clock and DAC compensation state. The WM5102 patch is compiled to a no-op when `CONFIG_MFD_WM5102` is disabled, which can hide missing patch support in trimmed builds.

## Test and Build Signals
Build signals include Arizona MFD core and codec/extcon/input/regulator consumers compiling for multiple variants. Runtime signals include regulator bulk enable success, MCLK acquisition, variant patch success, IRQ requests mapping below `ARIZONA_NUM_IRQ`, notifier delivery, balanced 32 kHz enable/disable, and stable DAPM/codec probe using shared `struct arizona`.
