# Research: sources/linux/drivers/hte/hte.c

## Purpose
This file implements the generic Hardware Timestamping Engine framework. It lets providers register HTE chips, lets consumers get/request/enable/disable timestamp descriptors, routes provider-pushed timestamp events to callbacks, and exposes debugfs counters.

## Important APIs/Data Structures
- Global `hte_devices` list tracks registered providers under `hte_lock`.
- `struct hte_device` wraps a provider `hte_chip`, module owner, debugfs root, request count, and an array of per-line `struct hte_ts_info`.
- `struct hte_ts_info` holds translated line ID, request/registered/disabled/work flags, callback pointers, sequence counter, optional line name, debugfs state, locks, and client data.
- Exported consumer APIs include `of_hte_req_count()`, `hte_init_line_attr()`, `hte_ts_get()`, `hte_request_ts_ns()`, `devm_hte_request_ts_ns()`, `hte_enable_ts()`, `hte_disable_ts()`, `hte_ts_put()`, and `hte_get_clk_src_info()`.
- Exported provider APIs include `hte_push_ts_ns()` and `devm_hte_register_chip()`.

## Control Flow
- Providers call `devm_hte_register_chip()`, which validates required ops, allocates an `hte_device` with one `hte_ts_info` per line, initializes locks, pins the OF node, adds the provider to the global list, and creates debugfs state.
- Consumers initialize a descriptor, then call `hte_ts_get()`. OF consumers parse `timestamps` and `timestamp-names`; non-OF consumers are matched by provider `match_from_linedata`.
- The provider's `xlate_of` or `xlate_plat` callback maps the consumer line to a provider `xlated_id`, and the framework binds that line if not already requested.
- `hte_request_ts_ns()` installs callbacks and client data, invokes provider `request()`, initializes sequence/debugfs state, and marks the line registered.
- Providers call `hte_push_ts_ns()` from event paths; the framework assigns a sequence number, drops events for unregistered/disabled lines, invokes the primary callback, and queues optional secondary work when requested.
- `hte_ts_put()` releases provider resources, removes debugfs state, flushes queued secondary callback work when needed, resets per-line state, clears descriptor data, and drops the provider module reference.

## Dependencies
- Uses `linux/hte.h` public contracts, OF parsing, module ownership, debugfs, workqueues, mutexes, spinlocks, atomics, and managed device actions.
- Provider chips must supply at least `request` and `release`; optional ops include enable, disable, clock info, OF/platform translation, and line-data matching.

## Integration Points
- Tegra provider registers an `hte_chip` here and pushes events through `hte_push_ts_ns()`.
- Tegra test driver and other consumers call the descriptor/request APIs.
- Debugfs creates `/sys/kernel/debug/hte/<chip>/` with total/requested counts and per-line dropped timestamp counters when enabled.

## Risks
- `hte_unregister_chip()` frees the provider wrapper without checking active requested lines; provider removal must be ordered so consumers are gone first or devm cleanup handles them.
- `hte_push_ts_ns()` invokes the primary callback under `ei->slock`; callbacks must be non-sleeping and short.
- Secondary callback scheduling uses a flag but does not coalesce payload data; the secondary callback receives only client data, not the timestamp event.
- Descriptor state transitions distinguish `HTE_TS_REQ` and `HTE_TS_REGISTERED`; incorrect consumer ordering returns `-EUSERS` or `-EINVAL`.
- OF parsing calls `of_node_put(args->np)` before provider lookup uses the node pointer for matching, which relies on immediate use and existing device-node lifetime.

## Test/Build Signals
- `CONFIG_HTE` builds this framework.
- Registration failures identify missing provider ops or invalid chip/dev/OF state.
- Runtime signals include successful descriptor acquisition, provider request/release callbacks, monotonically increasing event sequence numbers, and debugfs dropped timestamp counters for disabled/unregistered lines.
