# Research: sources/linux/drivers/counter/stm32-timer-cnt.c

## Purpose
This driver exposes a general STM32 timer as a generic Counter device with support for plain up-counting, quadrature encoder modes, capture channels, overflow accounting, and interrupt-backed Counter events.

## Important APIs/Data Structures
- `struct stm32_timer_cnt` stores the regmap, timer clock, maximum ARR value, enabled state, backed-up registers for suspend, detected channel count, IRQ count, a spinlock, and an overflow counter.
- Counter extensions include `direction`, `enable`, `ceiling`, `prescaler`, capture array entries, and `num_overflows`.
- `stm32_count_events_configure()` maps active watches to DIER bits and capture-channel input configuration.
- `stm32_count_watch_validate()` constrains event requests based on available IRQs and detected channel count.
- `stm32_timer_cnt_isr()` bridges hardware status flags into generic Counter events via `counter_push_event()`.

## Control Flow
- `stm32_timer_cnt_probe()` gets parent MFD data, determines whether encoder mode is supported by inspecting sibling DT trigger nodes, detects how many capture/compare channels exist in hardware, requests the relevant IRQs, resets `TIM_TISEL`, fills the Counter device, and registers it.
- Function reads/writes map `TIM_SMCR_SMS` between generic Counter functions and hardware encoder modes; writes temporarily disable counting, update mode bits, issue an update event, then restore the old enable state.
- Enable writes toggle the timer clock in sync with `TIM_CR1_CEN`.
- `events_configure()` walks the generic `events_list` prepared by the chrdev layer, enables overflow and/or capture interrupts, and configures input capture mode per channel.
- The ISR increments `nb_ovf` on update events and pushes `OVERFLOW_UNDERFLOW` or `CAPTURE` notifications for watched conditions.

## Dependencies
- Depends on the STM32 timers MFD parent, regmap, platform IRQs, pinctrl PM helpers, and the Counter chrdev event model.
- Uses both normal register reads/writes and spinlock-protected software overflow accounting.

## Integration Points
- Strongly integrated with `counter-chrdev.c`: it implements both `events_configure` and `watch_validate`, and emits events through `counter_push_event()`.
- The `Clock` signal publishes a frequency extension derived from the timer input clock.
- Parent-supplied `nr_irqs` and `irq[]` determine whether event support is actually available.

## Risks
- Event support is optional; without IRQs, watch requests fail with `-EOPNOTSUPP`, which userspace must handle.
- Hardware channel detection is based on probing writable CCER bits; unusual timer variants could expose edge cases there.
- The driver maintains generic signal ordering even for unsupported channels, so some synapses intentionally report `COUNTER_SYNAPSE_ACTION_NONE`; userspace must not equate presence of a signal object with physical availability.

## Test/Build Signals
- Built as a platform driver for `st,stm32-timer-counter` and `st,stm32mp25-timer-counter`.
- Runtime validation signals include visible capture array attributes, overflow counter increments, and event delivery for watched capture/overflow conditions.
- PM support explicitly saves and restores key timer registers, so low-power transitions are part of the intended behavior.
