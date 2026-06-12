# Research: sources/linux/drivers/iio/dac/stm32-dac.c

## Purpose
This file implements the STM32 per-channel IIO DAC platform driver. Each child node exposes one STM32 DAC output channel as a separate IIO device using resources provided by the STM32 DAC core driver.

## Important APIs/Data Structures
`struct stm32_dac` stores a pointer to shared `stm32_dac_common` and a mutex protecting control-register updates against PM races. Static `stm32_dac_channels` defines channel 1 and channel 2 as 12-bit voltage outputs with raw, scale, powerdown, and powerdown-mode attributes. The IIO info table provides raw read/write and debugfs register access.

## Control Flow
Probe allocates an IIO device, obtains the parent's common data with `dev_get_drvdata()`, initializes channel selection from the child node `reg` property, enables runtime PM with autosuspend, registers the IIO device, and autosuspends. Powerdown writes parse a boolean and call `stm32_dac_set_enable_state()` with the inverse. Enabling resumes the parent, checks current enable state under lock, updates the channel enable bit in `STM32_DAC_CR`, and delays when `hfsel` is active. Disabling clears the bit and schedules autosuspend. Raw writes write the channel holding register; raw reads read the output register. Suspend refuses to proceed if the channel is still enabled.

## Dependencies
The driver depends on platform-device child probing, OF `reg` properties, runtime PM, IIO direct mode, regmap supplied by the core, and the local STM32 DAC core header.

## Integration Points
The compatible is `st,stm32-dac`, used for child nodes populated by the core. The driver integrates with the parent through `stm32_dac_common`, sharing register access, reference voltage, and H7 timing knowledge. Users see one IIO output channel per child platform device.

## Risks
Suspend returns `-EBUSY` if the DAC is enabled, so users must power down outputs before system suspend. Runtime PM is tied to enable state; raw writes do not independently resume the parent, so normal use expects the channel to be enabled through powerdown control before output changes. Channel selection accepts only `reg` values matching 1 or 2. The powerdown-mode enum is a single fixed `three_state` value.

## Test/Build Signals
The file registers through `module_platform_driver(stm32_dac_driver)`. Probe diagnostics include missing OF node, invalid/missing `reg`, IIO registration failure, and PM setup unwinding. Runtime tests should cover channel 1 and 2 register selection, enable/disable PM balance, raw read/write, scale from parent `vref_mv`, debugfs access, H7 delay behavior via `hfsel`, and suspend refusal while enabled.
