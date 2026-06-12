# Research: sources/linux/drivers/pwm/pwm-stm32.c

## Purpose
This driver supports STM32 general-purpose/advanced timer PWM outputs and optional input capture. It uses the PWM waveform API to round, read, and write hardware waveform state, and can capture input duty/period using timer DMA burst reads when DMA is enabled.

## Important APIs and Data Structures
`struct stm32_pwm` stores the lock, timer clock, parent regmap, max ARR, complementary-output capability, optional breakinput configuration, and DMA capture buffer. `struct stm32_pwm_waveform` is the hardware representation containing CCER, PSC, ARR, and CCR values. `stm32pwm_ops` registers waveform callbacks plus optional `.capture`.

## Control Flow
Probe gets parent `struct stm32_timers`, detects channels and already enabled outputs, configures optional breakinputs, detects complementary outputs, takes an exclusive clock-rate hold, validates the clock, initializes clock refcount for active channels, and registers the chip. Waveform rounding computes PSC/ARR/CCR from requested duty, period, and offset while respecting active shared channels. Writing a waveform updates PSC/ARR only if no other active channel conflicts, sets polarity, CCR, output mode, main output enable, channel enables, update generation, and counter enable. Disabling clears channel bits and stops the counter when all outputs are off.

## Dependencies
The driver depends on the STM32 timers MFD, regmap, clocks, pinctrl PM, OF properties, optional DMA engine, mutexes, bitfield helpers, and the PWM waveform API.

## Integration Points
OF compatibles are `st,stm32-pwm` and `st,stm32mp25-pwm`. It integrates with parent timer DMA via `stm32_timers_dma_burst_read()` and with `st,breakinput` device-tree data for safety inputs.

## Risks
PSC and ARR are shared by active channels, so conflicting waveform writes return `-EBUSY`. Capture requires no active output channels and depends on DMA timing; the code includes race correction for falling-edge DMA ordering. Suspend refuses active PWM consumers.

## Test and Build Signals
Validation should include waveform round-trip conversion, active-channel conflict handling, complementary output detection, breakinput restoration on resume, DMA capture paths, and clock-rate rejection above 1 GHz.
