# Research: sources/linux/include/linux/mfd/madera/core.h

## Purpose
This header defines the internal shared core state for Cirrus Logic Madera codec MFD devices. It identifies supported codec variants, clock and supply limits, GPIO function IDs, notifier event IDs, and the `struct madera` state shared between MFD core and child drivers.

## Important APIs/Data Structures
`enum madera_type` identifies CS47L35, CS47L85, CS47L90, CS47L91, CS47L92, CS47L93, WM1840, CS47L15, and CS42L92. Clock indexes name MCLK1 through MCLK3. Limit macros describe maximum core supplies, GPIOs, MICBIAS outputs, headphone outputs, and per-device GPIO counts.

Notifier event bits cover voice trigger, headphone detection, and microphone detection. The GPIO function namespace maps GPIO pins to alternate modes such as GPIO, DSP GPIO, IRQ outputs, FLL clocks/locks, OPCLK, PWM, SPDIF, headphone/mic detect, DRC/ASRC lock signals, DSP IRQs, output short/enabled/disabled signals, speaker warnings, timers, and event log FIFO states.

`struct madera` contains 16-bit and 32-bit regmaps, device identity and revision, supply and DCVDD state, platform data, IRQ child state, MCLK bulk data, MICBIAS topology, DAPM pointer and lock, headphone enable/clamp/short status, and a blocking notifier chain.

## Control Flow
The parent MFD identifies the codec type, initializes regmaps, regulators, clocks, platform data, IRQ support, and child devices. Child drivers consume `struct madera` for register access, clock/supply state, DAPM coordination, GPIO functions, and event notification. Headphone and microphone detection paths update shared state and notify interested ASoC machine drivers.

## Dependencies
The header depends on clock, GPIO descriptor, interrupt, regulator, mutex, notifier, and regmap infrastructure. It also includes Madera platform data and forward-declares the ASoC DAPM context.

## Integration Points
Integration points include Madera MFD core, IRQ chip child, regulator and clock control, GPIO/pinctrl, ASoC codec/DAPM, headphone and microphone detection, DSP event reporting, and board platform data from `madera/pdata.h`.

## Risks
This is explicitly internal to Madera child drivers; external users depending on `struct madera` layout risk tight coupling. GPIO function values are hardware ABI constants and include per-device capability differences, so unsupported function programming can misroute pins. DAPM pointer access is protected by `dapm_ptr_lock`; bypassing that lock can race codec bind/unbind. Output clamp/short arrays are sized by `MADERA_MAX_HP_OUTPUT`, so output indexes must be validated.

## Test/Build Signals
Build signals include Madera core, IRQ, GPIO, regulator, clock, and ASoC codec users compiling with the shared structure. Runtime signals include correct codec type/revision detection, supply enablement, MCLK registration, IRQ child setup, notifier events for HPDET/MICDET/voice trigger, and stable DAPM pointer access under bind/unbind tests.
