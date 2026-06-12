# Research: sources/linux/include/linux/framer/framer.h

## Purpose
This header declares the consumer-facing generic framer framework. A framer represents telecom line-interface hardware with configurable E1/T1 mode, clocking, power/runtime-PM control, status reporting, and notifier support.

## Important APIs/Data Structures
- `enum framer_iface` selects E1 or T1.
- `enum framer_clock_type` selects external or internal clocking.
- `struct framer_config` carries interface, clock type, and line clock rate.
- `struct framer_status` currently reports `link_is_on`.
- `enum framer_event` includes `FRAMER_EVENT_STATUS`.
- `struct framer` stores device, id, ops, mutex, init/power reference counts, regulator, notification work, notifier list, polling work, and previous status.
- Enabled builds expose runtime PM get/put helpers, init/exit, power on/off, get/set config, get status, notifier register/unregister, get/put, and devm get helpers.
- Disabled builds return `-ENOSYS`, `ERR_PTR(-ENOSYS)`, or `NULL` for optional get.

## Control Flow
Consumers acquire a framer, initialize it, power it on, set or read configuration, read link status, optionally register a notifier, and finally power off, exit, and put the framer. The core serializes operations and manages shared init/power counts.

## Dependencies
The header depends on error-pointer helpers, mutexes, notifier chains, device tree, device model, workqueues, and provider-defined operations.

## Integration Points
It is consumed by line-card, WAN, or telecom drivers that need a generic interface to framer chips. Provider operations are declared separately in `framer-provider.h`.

## Risks
Consumers must handle optional framework absence. Init and power calls must be balanced, especially when multiple consumers share a framer. Status notifier callbacks depend on provider notification or polling support. Configuration values must match hardware capabilities.

## Test/Build Signals
Build with `CONFIG_GENERIC_FRAMER` enabled and disabled. Runtime tests should verify get/devm-get behavior, balanced init/power reference counts, config round-trips, status reads, notifier delivery, and optional-get returning `NULL` when absent.
