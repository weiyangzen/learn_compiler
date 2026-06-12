# Research: sources/linux/drivers/media/rc/pwm-ir-tx.c

## Purpose
This platform driver exposes a PWM device as an rc-core raw IR transmitter. It converts rc-core transmit buffers, which alternate pulse and space durations in microseconds, into PWM enable/disable transitions at a configured carrier frequency and duty cycle.

## Important APIs/data structures
`struct pwm_ir` stores the PWM handle, optional high-resolution timer machinery, current carrier and duty cycle, and the active transmit buffer state. The rc-core callbacks are `pwm_ir_set_duty_cycle`, `pwm_ir_set_carrier`, `pwm_ir_tx_sleep`, and `pwm_ir_tx_atomic`. Device matching is via `pwm_ir_of_match`, with compatibles `pwm-ir-tx` and `nokia,n900-ir`.

The driver uses `devm_pwm_get`, `pwm_init_state`, `pwm_set_relative_duty_cycle`, `pwm_apply_might_sleep`, and `pwm_apply_atomic`. It registers an `RC_DRIVER_IR_RAW_TX` device through `devm_rc_allocate_device` and `devm_rc_register_device`.

## Control flow
Probe allocates `struct pwm_ir`, obtains the PWM, initializes default `38000` Hz carrier and `50` percent duty cycle, then creates an rc-core transmit-only device. If `pwm_might_sleep()` is true, transmission uses a synchronous sleep loop; otherwise it initializes a completion and hrtimer and uses the atomic path.

The sleep path applies a new PWM state for each pulse or space, advances an absolute edge timestamp, then sleeps until the next edge. The atomic path stores transmit state in `struct pwm_ir`, starts the hrtimer immediately, and waits for completion. The hrtimer applies each state and advances its expiry by the current duration until the buffer is exhausted.

## Dependencies
This file depends on the PWM framework, hrtimers, completions, platform bus probing, device tree matching, and rc-core transmit callbacks. It does not implement protocol encoding; users of rc-core must supply raw pulse/space buffers.

## Integration points
The driver integrates with firmware through OF compatibles and with rc-core through `rcdev->tx_ir`, `s_tx_duty_cycle`, and `s_tx_carrier`. It also inherits PWM provider limitations: sleeping PWM providers use the less accurate path, while atomic-capable providers can schedule edges through hrtimer callbacks.

## Risks
The atomic transmit path stores a pointer to a stack-local `struct pwm_state` from `pwm_ir_tx_atomic` and uses it from the hrtimer while the function is waiting for completion; this is valid only because the function blocks until completion. The timer applies the state before checking whether `txbuf_index >= txbuf_len`, so boundary behavior should be reviewed carefully. Timing quality depends strongly on scheduler latency for sleeping PWM providers and on `pwm_apply_atomic` support for atomic providers.

## Test/build signals
Build signals are the `module_platform_driver` declaration and OF match table. Runtime tests should cover carrier validation, duty-cycle changes, transmit on both sleeping and atomic PWM providers, and oscilloscope-level timing verification for long buffers.
