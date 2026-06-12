# Research: sources/linux/include/linux/mfd/madera/registers.h

## Purpose
This header is the authoritative Madera codec register and bitfield dictionary. It defines register addresses and masks/shifts for reset, control interface, write sequencer, tone/haptics, clocks, FLLs, regulators, MICBIAS, headphone and microphone detection, inputs, outputs, digital audio interfaces, SLIMbus, mixers, DSP blocks, GPIO, interrupts, debounce, IRQ control, and OTP calibration.

## Important APIs/Data Structures
There are no C functions or structures. The API is the macro namespace: `MADERA_*` register addresses, device-specific aliases such as `CS47L35_*`, `CS47L92_*`, `CS47L15_*`, and `WM1840_*`, plus field constants with value, mask, and shift forms.

The address map is grouped by hardware block: core/system control, clock/FLL control, analogue supplies and detection, input ADC/DMIC controls, output DAC/headphone/speaker controls, AIF/SPDIF/SLIMbus controls, mixer source/volume registers, DSP memory/control/status, GPIO, IRQ status/mask/raw status, interrupt debounce, and OTP HPDET calibration fields.

## Control Flow
No executable flow is implemented. Madera core and child drivers use these constants with regmap reads, writes, updates, IRQ tables, DAPM routes, clock programming, DSP loading, detection logic, and calibration handling. Control flow in consumers is driven by hardware state read from status fields and by writes to enable/configuration fields.

## Dependencies
The header is self-contained at the C level but assumes consumers use Linux regmap and interrupt frameworks. Its constants pair with `madera/core.h` state and Madera codec/IRQ/GPIO/ASoC drivers.

## Integration Points
Integration points include the MFD core, regmap configuration, IRQ chip, clock/FLL drivers, regulator and MICBIAS control, ASoC codec routes, DSP firmware support, GPIO function programming, headphone/microphone detection, haptics, and OTP calibration reads.

## Risks
The file is large and hardware-specific; a wrong mask or shift can corrupt neighboring packed fields. Several blocks have variant-specific addresses and aliases, so consumers must branch on codec type before using CS47L35, CS47L92, CS47L15, WM1840, or generic Madera constants. Interrupt status, raw status, mask, and debounce registers have similar names but different semantics. OTP calibration and DSP memory addresses are especially sensitive to accidental writes.

## Test/Build Signals
Build signals include clean compilation of all Madera consumers against the macro names. Runtime signals include successful reset and revision reads, stable clock/FLL lock status, working AIF and mixer programming, correct IRQ mask/status decoding, valid HPDET/MICDET behavior, DSP boot/status transitions, and OTP calibration values being read from the expected fields.
