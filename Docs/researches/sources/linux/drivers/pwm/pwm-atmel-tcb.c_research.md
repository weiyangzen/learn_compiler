# Research: sources/linux/drivers/pwm/pwm-atmel-tcb.c

## Purpose
`pwm-atmel-tcb.c` uses an Atmel Timer Counter Block channel as a two-output PWM generator. The two PWM outputs in a TCB channel share period/divider settings.

## Important APIs/Data Structures
- `struct atmel_tcb_pwm_chip` stores regmap, clocks, channel number, counter width, spinlock, cached per-output settings, and suspend backup registers.
- `struct atmel_tcb_pwm_device` stores divider, duty, and period counts.
- `atmel_tcb_pwm_ops` provides `.request`, `.free`, and `.apply`.
- TCB configuration data selects 16-bit or 32-bit counters and optional generic clock support.

## Control Flow
Probe reads the TCB channel from `reg`, gets the parent syscon regmap and clocks, determines counter width from parent compatible, enables and rate-locks clocks, marks the chip atomic, and registers two PWMs. Request enables the channel clock and initializes waveform mode. Apply locks the chip; disabled states program software-trigger output behavior, while enabled states compute divider/counts, enforce shared-period constraints with the sibling PWM, write RA/RB/RC and CMR actions, then software-trigger and enable the timer.

## Dependencies
The driver depends on Atmel TCB register definitions, syscon regmap, OF clocks from the TCB parent, clock rate exclusivity APIs, spinlocks, and the PWM framework.

## Integration Points
It binds to `atmel,tcb-pwm` child nodes and reads parent compatibles such as `atmel,at91rm9200-tcb`, `atmel,at91sam9x5-tcb`, and `atmel,sama5d2-tcb`. It exposes two PWM channels per configured TCB channel.

## Risks
Both PWM outputs in a group must share period and divider, so conflicting consumer requests fail. The atomic flag is only valid because register paths use regmap and spinlock-safe assumptions; sleeping dependencies would violate atomic users. There is no `.get_state`, so initial hardware state is only partially captured at request time.

## Test/Build Signals
Build requires `CONFIG_PWM_ATMEL_TCB` and regmap MMIO. Runtime tests should cover sibling period conflicts, zero-duty and full-duty polarity behavior, slow-clock fallback, 16-bit versus 32-bit counter limits, suspend/resume register restore, and `pwm_apply_atomic()` use.
