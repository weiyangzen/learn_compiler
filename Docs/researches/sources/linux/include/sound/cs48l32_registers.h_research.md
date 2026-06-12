# Research: sources/linux/include/sound/cs48l32_registers.h

## Purpose
`cs48l32_registers.h` is the symbolic register map for the Cirrus Logic CS48L32. It names register offsets across identity, GPIO, clocks, FLL, power, micbias, audio input, PDM, ASP, routing, ISRC, EQ, DRC, tone/noise, ultrasonic, DSP memory, and IRQ blocks.

## Important APIs/Data Structures
The file exports only `#define` register-address constants. Low-address groups include `CS48L32_DEVID`, `CS48L32_REVID`, `CS48L32_SFT_RESET`, GPIO controls, system/sample/DSP clocks, and FLL controls. Audio-path groups include input controls, ADC analog controls, ASP enables and controls, mixer/routing input selectors, ISRC/EQ/DRC/LHPF controls, and tone/noise registers. High-address groups cover DSP SRAM setup, packed/unpacked X/Y memory windows, DSP system information, scratch registers, CCM/core control, stream arbitration, IRQ status/event/mask registers, and DSP sample-rate/frequency symbols.

## Control Flow
There is no executable flow. The address sequence implies a driver flow of identity check, reset, clock/FLL setup, power/micbias enablement, input and serial-port configuration, routing to DSP or ASRC/EQ/DRC blocks, DSP firmware/memory interaction, and IRQ status/mask handling.

## Dependencies
The header has no C include dependencies. It depends semantically on a CS48L32 regmap implementation that understands the register address width and can access both normal peripheral registers and large DSP memory windows.

## Integration Points
It integrates with `cs48l32.h` through the `struct cs48l32.regmap` field. ASoC controls, DAPM widgets, DAI operations, DSP firmware loading, and IRQ handlers use these symbols as stable offsets rather than hard-coded numeric addresses.

## Risks
The file is pure constants, so mistakes compile cleanly but can redirect register writes. The wide address range means callers must use a regmap configuration that accepts the maximum DSP addresses. Repeated pattern registers, such as ASP TX/RX slots or EQ coefficient banks, are easy to index incorrectly.

## Test/Build Signals
Build signals are successful compilation of code that includes both CS48L32 public and register headers. Runtime signals include correct device/revision reads, successful soft reset, stable clock/FLL programming, valid DSP memory transactions, and IRQ bits being masked/cleared as expected.
