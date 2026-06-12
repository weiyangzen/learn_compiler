# Research: sources/linux/include/trace/events/devlink.h

## Purpose
This header defines the `devlink` tracepoint ABI for hardware-management messages, hardware errors, health reporter activity, recovery aborts, reporter state transitions, and packet trap reports. It is guarded by `IS_ENABLED(CONFIG_NET_DEVLINK)`: when devlink is enabled it emits real tracepoint definitions, and when disabled it supplies only the minimal header guard and `<net/devlink.h>` include path.

## Important APIs/data structures
The exported trace events are `devlink_hwmsg`, `devlink_hwerr`, `devlink_health_report`, `devlink_health_recover_aborted`, `devlink_health_reporter_state_update`, and `devlink_trap_report`. Their primary API inputs are `const struct devlink *`, `struct sk_buff *`, and `const struct devlink_trap_metadata *`. The event payloads consistently store `bus_name`, `dev_name`, and `driver_name` through `devlink_bus_name()`, `devlink_dev_name()`, and `devlink_dev_driver_name()`. `devlink_hwmsg` also records direction, type, byte buffer, and length; health events add reporter name, text, state, or elapsed recovery time; trap reports store trap, group, and optional input netdevice name.

## Control flow
Each tracepoint follows the normal `TRACE_EVENT` macro path: `TP_PROTO` declares the caller contract, `TP_STRUCT__entry` chooses stable ring-buffer fields, `TP_fast_assign` snapshots current object state, and `TP_printk` formats the record. Dynamic arrays are used for hardware message buffers, and strings are copied into trace storage before printing.

## Dependencies
The header depends on `<linux/device.h>`, `<net/devlink.h>`, and `<linux/tracepoint.h>`. It also relies on `IFNAMSIZ`, `struct net_device`, `strscpy()`, and trace formatting helpers such as `__string`, `__dynamic_array`, and `%*phD`.

## Integration points
Callers in devlink core and drivers use these events to correlate management traffic, reporter messages, trap metadata, and recovery decisions under the `devlink` trace system. The final `#include <trace/define_trace.h>` is intentionally outside the include guard so one C translation unit can instantiate the tracepoints.

## Risks
Trace callers must pass valid `devlink` objects and string pointers until `TP_fast_assign` completes. `devlink_hwmsg` copies `len` bytes into the trace record, so large buffers increase trace overhead. `devlink_trap_report` dereferences `metadata` and its names directly and only treats `metadata->input_dev` as optional.

## Test/build signals
Build coverage comes from compiling with `CONFIG_NET_DEVLINK` enabled and disabled. Runtime smoke checks can enable `devlink:*` events in ftrace/perf and exercise devlink health, trap, and hardware-message paths. Format or dependency breakage would surface as trace header compilation errors, usually in the translation unit that defines `CREATE_TRACE_POINTS`.
