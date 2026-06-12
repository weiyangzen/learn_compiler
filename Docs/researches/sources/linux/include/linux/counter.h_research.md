# Research: sources/linux/include/linux/counter.h

## Purpose
Defines the kernel Counter subsystem driver interface for devices exposing counts, signals, synapses, events, extensions, sysfs attributes, and character-device event delivery.

## Important APIs/Data Structures
`enum counter_comp_type` classifies extension component value types. `struct counter_comp` stores component name, private data, and read/write callback unions for device, count, signal, synapse, enum, and array attributes. `struct counter_signal`, `struct counter_synapse`, and `struct counter_count` model hardware signals, signal-to-count relationships, and count channels. `struct counter_event_node` represents watched events. `struct counter_ops` supplies driver callbacks for signal/count/function/action access, event configuration, and watch validation. `struct counter_device` stores driver metadata plus internal device, cdev, event lists, FIFO, wait queue, and locks. Constructor macros define common extension components.

## Control Flow
Drivers allocate a `counter_device`, fill signals/counts/extensions and ops, then register it with `counter_add()` or devm helpers. Userspace reads/writes attributes through component callbacks. Event watch configuration builds event lists, driver `events_configure()` applies hardware configuration, and `counter_push_event()` queues detected events for character-device readers.

## Dependencies
The header depends on array sizing, cdevs, device core, kfifo, mutexes, spinlocks, wait queues, kernel types, and UAPI counter enums/events/watches.

## Integration Points
Counter hardware drivers use this as their primary subsystem contract. It connects sysfs component attributes, character-device event delivery, driver-private data via `counter_priv()`, managed registration, and UAPI event/watch definitions.

## Risks
Callback unions require the `type` and macro-selected function pointers to match exactly. Event list and FIFO locking must protect concurrent userspace configuration, interrupt-driven event pushes, and device removal. Driver callbacks must not be used after removal, hence `ops_exist_lock`.

## Test/Build Signals
Build counter drivers using scalar, enum, bool, and array components. Runtime signals include sysfs read/write correctness, event watch validation, blocking character-device reads, event FIFO behavior, managed cleanup, and safe removal while userspace holds file descriptors.
