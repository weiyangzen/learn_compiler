# Research: sources/linux/drivers/pwm/pwm-rzg2l-gpt.c

## Purpose
This driver supports the Renesas RZ/G2L General PWM Timer as 16 logical PWM outputs over eight hardware GPT channels. Each hardware channel has two IOs that share the timer counter, period, prescaler, and mode.

## Important APIs and Data Structures
`struct rzg2l_gpt_chip` contains the MMIO base, mutex protecting shared channel resources, clock rate in kHz, cached period ticks, per-channel request counts, and per-channel enable counts. Helper macros map logical `hwpwm` values to hardware channel and subchannel register offsets.

## Control Flow
Probe maps MMIO, deasserts reset, enables the clock, takes an exclusive clock-rate hold, validates the rate, initializes the mutex, and registers 16 PWMs. Request/free update the shared channel request count. Apply rejects non-normal polarity, handles disable by clearing the subchannel output and stopping the counter only when the last subchannel is disabled, or configures period/duty under the lock before enabling the output.

## Dependencies
The driver depends on platform MMIO, reset controls, enabled clocks, exclusive clock-rate management, mutex guards, bitfield helpers, and the PWM core. Its arithmetic assumes the peripheral clock is no more than 1 GHz and divisible by 1000.

## Integration Points
The OF compatible is `renesas,rzg2l-gpt`. It integrates with the PWM core through request/free/get_state/apply, and with SoC reset/clock providers through managed reset deassertion and enabled clock acquisition.

## Risks
Sibling IOs on the same GPT channel must currently use the same period; if a sibling is enabled and the new request would reduce the cached period, the driver returns `-EBUSY`. The source comment notes that disabling one channel can stop the other when both are used, making shared-channel consumer coordination important. Only normal polarity is supported.

## Test and Build Signals
Useful runtime checks include clock-rate validation messages, successful reset deassertion, period conflict behavior with both subchannels requested, and `.get_state()` reconstruction from GTCR/GTPR/GTCCR. Build requires reset, clock, OF, and PWM core support.
