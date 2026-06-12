# Research: sources/linux/drivers/pwm/pwm-microchip-core.c

## Purpose
Microchip FPGA corePWM driver for a soft IP block with 16 outputs, shared period registers, optional shadow registers, and edge-based waveform generation.

## Important APIs/Data Structures
- `struct mchp_core_pwm_chip` stores clock, MMIO base, sync-update timestamp, shadow-register channel mask, and enabled-channel bitmap.
- Helpers calculate period/prescale, duty edge steps, apply edge registers, enable channels, and wait for shadow updates.
- PWM ops are `.apply` and `.get_state`.

## Control Flow
Probe maps MMIO, enables the clock, reads optional `microchip,sync-update-mask`, captures enabled-channel bits, enables synchronous update mode, initializes timestamp, and registers. Apply waits for pending sync update, disables immediately if requested, computes prescale/period steps from the clock, refuses period changes while other channels are enabled unless compatible with existing shared period, computes duty steps, writes shared period registers when unlocked, writes posedge/negedge registers based on polarity, and enables the channel. get_state waits for sync update, reads enable, shared period/prescale, edges, reconstructs period/duty/polarity, and handles equal-edge oddity by reporting a doubled period with full duty.

## Dependencies
Depends on OF compatible `microchip,corepwm-rtl-v4`, platform MMIO, common clock framework, optional DT sync mask property, ktime/fsleep, and PWM core.

## Integration Points
PWM consumers share one IP-wide period. DT synthesis details matter because shadow registers exist only for channels named by the sync-update mask.

## Risks
Period is chip-wide, so active channels lock period changes. Without shadow registers, multi-register updates can glitch. Equal posedge/negedge does not mean constant output, forcing special 0% handling. Very small requested periods are rejected to avoid edge ambiguity. Sync-update wait is time-based, not hardware-status-based.

## Test/Build Signals
Build with Microchip FPGA platform and PWM support. Runtime tests should cover shared-period conflicts, sync mask timing, 0%/100% duty, polarity readback, enabled bitmap initialization, and clock-rate validation below 1 GHz.
