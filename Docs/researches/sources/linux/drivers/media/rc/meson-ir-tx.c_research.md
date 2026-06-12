# Research: sources/linux/drivers/media/rc/meson-ir-tx.c

## Purpose
Implements the Amlogic Meson IR blaster platform driver. It registers a raw TX-only rc-core device and writes encoded pulse/space timing entries into the Meson IR blaster FIFO.

## Important APIs/Data Structures
- `struct meson_irtx` holds the MMIO base, transmit buffer state, carrier, duty cycle, clock rate, spinlock, and completion.
- `meson_irtx_set_mod()` programs carrier high/low counts from clock rate, carrier, and duty cycle.
- `meson_irtx_prepare_pulse()` and `meson_irtx_prepare_space()` convert microsecond durations into FIFO words with modulation/timebase bits.
- `meson_irtx_check_buf()` rejects pulse/space durations that cannot fit the hardware timebase fields.
- `meson_irtx_transmit()` implements `rc_dev->tx_ir`, allocates a converted FIFO buffer, starts FIFO filling, waits for completion, and frees state.
- `meson_irtx_set_carrier()` and `meson_irtx_set_duty_cycle()` implement transmit tuning callbacks.

## Control Flow
- Probe maps the MMIO resource, gets the IRQ, initializes defaults, discovers the modulator clock source, sets up the hardware, requests the FIFO interrupt, and registers `RC_DRIVER_IR_RAW_TX`.
- A transmit request validates input, converts alternating pulse/space durations, installs the buffer under the spinlock, primes the FIFO, then waits up to `IR_MAX_DURATION`.
- The IRQ handler clears the FIFO-threshold pending bit, sends more FIFO words while available, and completes the transmit when the buffer is exhausted.
- Carrier or duty-cycle changes immediately reprogram the modulation count register.

## Dependencies
- Platform device and device-tree matching for `amlogic,meson-g12a-ir-tx`.
- MMIO `readl`/`writel`, IRQ, clock, completion, spinlock, and managed allocation APIs.
- rc-core raw TX registration and LIRC transmit callbacks.

## Integration Points
- The rc-core TX callbacks are used by LIRC pulse/scancode transmit paths.
- Clock discovery uses the `xtal` clock and falls back to the internal 1 MHz timing model when the divided external clock is too slow.
- The driver is independent from the Meson receiver driver but shares the same rc subsystem and timing concepts.

## Risks
- Timing conversion uses rounded divisions and masked delay fields; boundary durations can underflow or wrap if validation changes.
- The transmit buffer is shared between process context and IRQ context, so spinlock protection and completion state are critical.
- Timeout handling frees the buffer after wait; late or spurious IRQs must not access stale memory.
- Carrier zero is rejected, but duty cycle is accepted as provided by callers; invalid duty-cycle ranges depend on rc-core/LIRC validation.

## Test/Build Signals
- Build coverage comes from the Meson IR TX platform driver config with rc-core enabled.
- Runtime validation should transmit short and long pulse arrays, change carrier/duty cycle, and verify IRQ completion without timeout.
- Device-tree and clock binding validation should include the compatible string, MMIO resource, IRQ, and `xtal` clock.
