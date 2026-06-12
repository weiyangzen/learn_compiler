# Research: sources/linux/drivers/counter/counter-sysfs.c

## Purpose
This file synthesizes the Counter sysfs representation from `struct counter_device`, `struct counter_count`, `struct counter_signal`, `struct counter_synapse`, and `struct counter_comp` metadata. It turns driver callback tables into readable and writable device attributes without each hardware driver hand-authoring sysfs files.

## Important APIs/Data Structures
- `struct counter_attribute` wraps a `struct device_attribute` together with Counter component metadata, scope, and parent pointer.
- `struct counter_attribute_group` accumulates dynamically created attributes before they are converted into `struct attribute_group`.
- The `counter_comp_*_show/store()` family dispatches reads and writes for scalar and array component types.
- `counter_sysfs_add()` is the exported constructor used by the Counter core.
- String tables such as `counter_function_str[]`, `counter_synapse_action_str[]`, and `counter_count_mode_str[]` provide enum-to-text translations for the ABI.

## Control Flow
- `counter_sysfs_add()` allocates per-group bookkeeping for `num_signals + num_counts + 1` directories, then calls `counter_sysfs_attr_add()` to populate them.
- `counter_sysfs_signals_add()` and `counter_sysfs_counts_add()` walk the driver's signal and count arrays, create directory names like `signal0` and `count0`, and fill them with core attributes plus driver extensions.
- `counter_sysfs_synapses_add()` creates per-synapse action attributes named from the referenced signal, for example `signal0_action`.
- `counter_attr_create()` chooses the correct show/store handlers and permissions from each `struct counter_comp` callback set, and automatically adds `*_available` attributes for enum-like fields.
- At the end, `counter_sysfs_add()` converts the temporary linked lists into `dev->groups[]`, which the device core later publishes when the Counter device is added.

## Dependencies
- Depends on `<linux/counter.h>` type metadata and on driver-populated `struct counter_ops` callbacks.
- Uses devres allocation heavily (`devm_kzalloc`, `devm_kcalloc`, `devm_kasprintf`) so attribute memory follows device lifetime automatically.
- Reads the event FIFO size from `counter->events`, tying sysfs to chrdev state initialized in `counter-chrdev.c`.

## Integration Points
- `counter-core.c` calls `counter_sysfs_add()` during `counter_add()`, before `cdev_device_add()`.
- Hardware drivers integrate by filling `counter->signals`, `counter->counts`, device extensions, and callback pointers; this file discovers everything through those structures.
- The same component metadata also feeds watch resolution in `counter-chrdev.c`, so sysfs naming and chrdev watch IDs stay aligned.

## Risks
- The sysfs ABI is generated, so mistakes in driver-provided metadata immediately become externally visible as missing attributes, wrong permissions, or wrong enum text.
- Array extension handling expands one logical component into multiple numbered attributes and component IDs; mismatches between array length and callback behavior can surface as confusing user-visible IDs.
- `counter_events_queue_size_write()` swaps out the FIFO under both reader and writer locks; it is careful, but resizing a live queue drops any pending events.
- Enum text arrays are indexed by driver-returned values, so invalid callback returns could produce out-of-range accesses if upstream invariants are violated.

## Test/Build Signals
- Built into the generic Counter subsystem and invoked for every registered Counter device.
- The file's strongest runtime signal is successful creation of grouped sysfs directories and typed attributes such as `name`, `count`, `function`, `*_available`, and `events_queue_size`.
- There are no standalone tests here; behavior is validated indirectly by sysfs enumeration and by whether driver callbacks support the advertised read/write paths.
