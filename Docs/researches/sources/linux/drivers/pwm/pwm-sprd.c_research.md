# Research: sources/linux/drivers/pwm/pwm-sprd.c

## Purpose
This driver supports Spreadtrum/Unisoc PWM blocks with up to four channels. Each channel has separate enable and output clocks, a prescaler, fixed MOD value usage, duty register, and enable bit.

## Important APIs and Data Structures
`struct sprd_pwm_chip` stores the shared MMIO base and per-channel `struct sprd_pwm_chn` records. Each channel owns two `clk_bulk_data` entries and a cached output clock rate. Register helpers apply a per-channel stride using `SPRD_PWM_REGS_SHIFT`.

## Control Flow
Probe discovers available channel clocks by attempting bulk clock acquisition for `enableN` and `pwmN`, determines `npwm`, maps registers, copies channel clock data, and registers the chip. `get_state()` enables a channel's clocks, reads enable/prescaler/duty, reports period based on fixed `SPRD_PWM_MOD_MAX`, and disables clocks again only if the channel is not enabled. Apply enables clocks before configuring a newly enabled channel, writes prescaler, MOD, and duty with duty last so hardware latches the new values, and disables clocks immediately when disabling an enabled channel.

## Dependencies
The driver depends on per-channel clock providers, platform MMIO, clock bulk APIs, and the PWM core. It uses 64-bit math for period conversion but stores each channel's clock rate as `u32`.

## Integration Points
The OF compatible is `sprd,ums512-pwm`. Clock names must follow the ordered `enable0`, `pwm0`, ..., `enable3`, `pwm3` pattern; missing clocks terminate channel discovery.

## Risks
Disable does not wait for the current period to complete and stops the PWM immediately. `get_state()` leaves clocks enabled for active channels to preserve runtime state accounting, so consumers and probe state must match expectations. Period precision is limited because the driver always uses MOD 255 and varies only prescaler.

## Test and Build Signals
Runtime tests should cover partial channel availability, duty-latch ordering, immediate disable behavior, and `.get_state()` clock handling for enabled versus disabled channels. Build requires clock bulk and PWM core support.
