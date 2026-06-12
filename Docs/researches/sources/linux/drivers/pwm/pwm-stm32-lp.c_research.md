# Research: sources/linux/drivers/pwm/pwm-stm32-lp.c

## Purpose
This driver exposes STM32 low-power timer PWM outputs. It supports either a single waveform output without capture/compare channels or multiple compare channels sharing one low-power timer prescaler and auto-reload value.

## Important APIs and Data Structures
`struct stm32_pwm_lp` stores the shared LPTIM clock, regmap, and number of compare channels. Helpers enforce whether prescaler and ARR can be changed (`stm32_pwm_lp_update_allowed()`) and manage CC channel enable/polarity (`stm32_pwm_lp_compare_channel_apply()`).

## Control Flow
Probe obtains parent `struct stm32_lptimer`, chooses `npwm` from `num_cc_chans`, assigns parent regmap and clock, and registers the chip. Apply disables CC and possibly the timer/clock for disabled states. For enabled states it computes prescaler, ARR, and compare values; rejects changes that would conflict with another enabled channel; updates CFGR only while the timer is disabled; enables the timer before ARR/CMP writes; polls write-complete flags; enables compare output; and starts continuous mode if needed.

## Dependencies
The driver depends on the STM32 LPTIMER MFD, regmap, clocks, pinctrl PM, bitfield helpers, polling helpers, and PWM core. It uses sleep delays when changing compare polarity on active channels.

## Integration Points
The OF compatible is `st,stm32-pwm-lp`. Suspend refuses to proceed if any PWM remains enabled, then selects sleep pinctrl state; resume restores default pinctrl state.

## Risks
Multiple compare channels share prescaler and ARR, so incompatible enabled-channel updates fail with `-EBUSY`. The register formula writes `prd - (1 + dty)` to CMP/CCR, so boundary conditions around 0% and 100% duty are hardware-specific and should be tested. Clock enable state is synchronized during `.get_state()` for initially enabled PWMs.

## Test and Build Signals
Tests should cover one-channel and multi-CC variants, polarity reconfiguration, ARR/CMP poll timeouts, shared-period conflicts, suspend refusal while active, and initial `.get_state()` clock refcounting.
