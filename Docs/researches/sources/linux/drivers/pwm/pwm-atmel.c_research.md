# Research: sources/linux/drivers/pwm/pwm-atmel.c

## Purpose
This driver supports the standalone Atmel/Microchip PWM controller with four channels, handling both v1 and v2 register layouts and different period register widths.

## Important APIs/Data Structures
- `struct atmel_pwm_data` combines register offsets and period-bit width for each SoC family.
- `struct atmel_pwm_chip` stores clock, MMIO base, variant data, and `update_pending` channel bits.
- Helpers calculate period (`CPRD`), duty (`CDTY`), prescaler, and pending update completion.
- `atmel_pwm_ops` provides `.apply` and `.get_state`.

## Control Flow
Probe allocates a four-channel chip, maps MMIO, gets a prepared clock, selects match data, enables the clock for already-running channels, and registers the chip. Apply either updates duty in-place when period and polarity are unchanged, or disables the channel, computes new period/duty registers, writes CMR and period/duty registers, and enables the channel. Disable waits for pending updates and for the status bit to clear before disabling the clock.

## Dependencies
The driver depends on OF match data, MMIO accessors, the common clock framework, jiffies/usleep timing, and the PWM core.

## Integration Points
It binds to compatibles including `atmel,at91sam9rl-pwm`, `atmel,sama5d2-pwm`, `atmel,sama5d3-pwm`, and `microchip,sam9x60-pwm`. It uses the PWM framework as a four-channel provider and supports state readback.

## Risks
The hardware generally must be stopped to update period or polarity, so changes can glitch or pause output. Pending-update tracking depends on reading an ISR that clears status. The source comments note that polarity changes during disabled apply are not honored. Prescaler overflow returns `-EINVAL`.

## Test/Build Signals
Build requires `CONFIG_PWM_ATMEL`. Runtime tests should cover v1/v2 register layouts, 16-bit and 32-bit period widths, in-place duty updates, disable waiting, bootloader-enabled channels, and `get_state()` after queued duty updates.
