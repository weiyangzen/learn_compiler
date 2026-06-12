# Research: sources/linux/drivers/s390/cio/qdio_thinint.c

## Purpose
`qdio_thinint.c` implements QDIO adapter interrupt support. It allocates device state change indicators, registers the adapter interrupt handler, configures subchannel indicators through CHSC, and delivers poll callbacks for thin-interrupt QDIO devices.

## Important APIs and Data Structures
- Defines `struct indicator_t { u32 ind; atomic_t count; }` and a pool of 63 non-shared indicators plus one shared indicator.
- Exports `last_ai_time`, `test_nonshared_ind()`, `qdio_establish_thinint()`, `qdio_shutdown_thinint()`, `qdio_thinint_init()`, and `qdio_thinint_exit()`.
- Maintains RCU-protected `tiq_list` of thin-interrupt QDIO devices.
- Uses `struct airq_struct tiqdio_airq`.

## Control Flow
- Init allocates indicators and registers the adapter interrupt handler.
- Establish chooses an indicator, programs summary/subchannel indicator addresses with `chsc_sadc()`, and adds the QDIO IRQ object to the RCU list.
- The adapter interrupt handler clears the shared indicator, iterates all registered thin QDIO devices under RCU, checks each indicator, clears non-shared indicators, calls `qdio_deliver_irq()`, and updates timing/perf counters.
- Shutdown removes the device from the RCU list, synchronizes, resets subchannel indicators, and releases the indicator reference.

## Dependencies
- Depends on s390 adapter interrupt APIs, `chsc_sadc()`, QDIO private state, lowcore interrupt clock, IRQ statistics, RCU lists, and `QDIO_AIRQ_ISC`.

## Integration Points
- `qdio_main.c` calls thinint establish/shutdown around queue establishment and shutdown.
- `qdio_start_irq()` uses `test_nonshared_ind()` to avoid losing pending input after re-enabling interrupts.
- Debug and performance counters record adapter interrupt activity.

## Risks
- Shared indicator users require list scanning; high sharing can increase interrupt work.
- Indicator lifetime is tied to RCU removal and CHSC reset; wrong ordering can deliver interrupts to freed QDIO state.
- `put_indicator()` uses `container_of(addr, ...)` before checking NULL, so callers must not pass NULL in practice.

## Test/Build Signals
- Build requires adapter interrupt and CHSC support.
- Runtime tests should cover non-thin QDIO no-op paths, non-shared and shared indicator allocation, adapter interrupt delivery, shutdown while interrupts are pending, `test_nonshared_ind()` behavior, and empty-list warning on module exit.
