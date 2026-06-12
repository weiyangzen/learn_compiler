# Research: sources/linux/drivers/counter/interrupt-cnt.c

## Purpose
This driver turns a rising-edge interrupt source, optionally paired with a GPIO input, into a simple Counter device. It is a minimal event-producing driver that increments a software counter and pushes generic Counter events from an IRQ handler.

## Important APIs/Data Structures
- `struct interrupt_cnt_priv` holds the atomic count, optional GPIO descriptor, IRQ number, enable state, lock, and embedded signal/synapse/count descriptors.
- `interrupt_cnt_isr()` increments the count and calls `counter_push_event(counter, COUNTER_EVENT_CHANGE_OF_STATE, 0)`.
- `interrupt_cnt_enable_read()/write()` expose a per-count enable extension.
- `interrupt_cnt_watch_validate()` restricts watches to channel `0` and event `COUNTER_EVENT_CHANGE_OF_STATE`.

## Control Flow
- `interrupt_cnt_probe()` allocates a managed Counter device, resolves an optional IRQ and optional GPIO, derives an IRQ from GPIO if necessary, rejects the case where neither source exists, builds one signal/one synapse/one count descriptor in private storage, and requests the IRQ with `IRQ_NOAUTOEN`.
- Userspace enables counting through the Counter `enable` extension, which calls `enable_irq()` or `disable_irq()` under a mutex.
- The ISR atomically increments the software counter and pushes an event into the generic Counter chrdev queue if a watch is active.
- Signal reads use `gpiod_get_value()` when a GPIO is present; otherwise signal reads fail with `-EINVAL`.

## Dependencies
- Depends on the Counter core, the chrdev event path (`counter_push_event()`), platform-device probing, GPIO consumer APIs, and Linux IRQ management.
- Uses `cleanup.h` guard macros for mutex locking style.

## Integration Points
- This is one of the clearest examples of a Counter driver that uses the event-watch infrastructure from `counter-chrdev.c`.
- The optional GPIO level read integrates with the generic `signal_read` callback so sysfs and event payloads can expose signal state.
- Device Tree matching is through `compatible = "interrupt-counter"`.

## Risks
- The driver assumes a rising-edge interrupt source; it does not support alternate trigger semantics in the Counter model.
- If only an IRQ exists and no GPIO is available, signal-level reads are unsupported even though counting still works.
- The count is stored in `atomic_long_t`, so the write path rejects values that do not fit the underlying architecture's `long`.

## Test/Build Signals
- Built as a platform driver aliased as `platform:interrupt-counter`.
- Runtime signals include a writable `enable` attribute, incrementing count values, and delivered `COUNTER_EVENT_CHANGE_OF_STATE` events when a watch is armed.
- There are no explicit tests in the file; IRQ delivery is the main behavioral proof.
