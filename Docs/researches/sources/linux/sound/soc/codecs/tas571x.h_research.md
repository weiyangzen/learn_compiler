# Research: sources/linux/sound/soc/codecs/tas571x.h

## Purpose
This header defines the shared TAS571x/TAS57xx register map used by `tas571x.c`, including base control registers, volume and mute fields, multi-byte input/PWM mux registers, and variant-specific biquad/mixer coefficient register addresses.

## Important APIs/Data Structures
The file is macro-only. Core register macros include clock, device ID, error status, system control, serial data interface, soft mute, master/channel volumes, modulation limit, PWM channel shutdown grouping, start/stop period, oscillator trim, backend error, input mux, channel source selection, and PWM mux. Bitfield macros cover SDI format, shutdown, soft-mute shifts, PWM channel shutdown masks, and related control bits. Variant blocks define 20-byte biquad ranges for TAS5707, TAS5717, and TAS5733 plus TAS5717 mixer registers.

## Control Flow
The header has no executable code. It directs `tas571x.c` control flow by naming the registers used in custom register-size detection, regmap access tables, per-chip defaults, DAI serial format programming, mute handling, coefficient controls, and variant-specific mixer/biquad controls.

## Dependencies
The header depends on generic kernel bit macros being available through including files. It is a local codec header and is not intended as an external user-space ABI.

## Integration Points
`tas571x.c` includes this header directly. Any new TAS571x-family variant support should extend this file with additional register definitions before adding controls/defaults in the C driver.

## Risks
Several chip variants share similar but not identical coefficient layouts; incorrect register aliases would expose controls at the wrong DSP addresses. Some macro names use historical field names such as `SHIFT` for values that are masks or bit values, so call sites must verify whether a macro is a shift count or already-shifted bit. Register definitions here implicitly determine which registers are treated as 1-, 2-, 4-, or multiword in the driver.

## Test/Build Signals
A successful build of `tas571x.c` is the primary compile signal. Functional validation should confirm that each compatible variant exposes controls mapped to the expected register addresses and that DAI/mute/default register writes align with datasheet-defined fields.
