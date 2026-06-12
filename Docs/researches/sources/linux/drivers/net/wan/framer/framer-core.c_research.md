# Research: sources/linux/drivers/net/wan/framer/framer-core.c

## Purpose
`framer-core.c` implements the generic framer framework. It creates the `framer` class, lets hardware providers create framer devices and register OF providers, lets consumers look them up from device tree, wraps runtime PM/regulator power sequencing, exposes init/exit/config/status operations, and provides status-change notification.

## Important APIs and Data Structures
The file operates on framework types declared outside the listed file set: `struct framer`, `struct framer_ops`, `struct framer_provider`, `struct framer_status`, and `struct framer_config`. It owns a global `framer_class`, `framer_provider_list`, `framer_provider_mutex`, and `framer_ida`.

Exported APIs include PM helpers (`framer_pm_runtime_get*`, `framer_pm_runtime_put*`), lifecycle calls (`framer_init`, `framer_exit`, `framer_power_on`, `framer_power_off`), config/status calls (`framer_get_status`, `framer_set_config`, `framer_get_config`), notifier helpers, consumer lookup (`framer_get`, `framer_put`, devm variants), framer creation/destruction, and provider registration helpers.

## Control Flow
`device_initcall(framer_core_init)` registers the class. Providers call `framer_create()` or `devm_framer_create()` with operation callbacks, then optionally register an OF provider. Consumers call `framer_get()` or `devm_framer_get()`, which parses a named phandle or walks parents, resolves a provider, takes a device reference, takes the provider module, and creates a device link.

At runtime, `framer_init()` runtime-resumes the framer, runs the provider `init` callback once for the first init user, and starts polling work when requested. `framer_power_on()` enables an optional `framer` regulator, resumes runtime PM, invokes provider `power_on` on the first user, and increments `power_count`. `framer_power_off()` mirrors that sequence. Status polling compares `prev_status` and emits `FRAMER_EVENT_STATUS` through a blocking notifier chain. Direct interrupt-context status changes use `framer_notify_status_change()` to schedule work before calling blocking notifiers.

## Dependencies
The framework depends on Linux device/class infrastructure, OF phandle parsing, IDA allocation, module references, device links, regulators, runtime PM, workqueues, mutexes, and blocking notifier chains. Provider drivers supply `struct framer_ops` callbacks and optional OF translation functions.

## Integration Points
PEF2256 integrates as a provider by calling `devm_framer_create()` and `devm_framer_provider_of_register()`. QMC HDLC integrates as a consumer through `devm_framer_optional_get()`, `framer_init()`, `framer_power_on/off()`, config APIs, and status notifiers. Device tree integration supports both explicit phandles and parent-provider lookup.

## Risks
Reference counting is critical. `framer_put()` removes the device link, releases module ownership, and drops the framer device reference; the visible code calls `module_put(framer->ops->owner)` twice, which looks like a serious module-reference bug unless balanced elsewhere. `framer_exit()` and `framer_power_off()` decrement counters without visible underflow protection. Polling work must be canceled before destroy. Provider lookup temporarily takes the provider owner only around `of_xlate`, so provider objects and returned framers must remain valid under the provider mutex and device references.

## Test and Build Signals
Build signals are successful export of the framer symbols and class registration through `device_initcall`. Runtime signals include `/sys/class/framer` devices named `framer-<parent>.<id>`, successful regulator acquisition or optional absence, correct probe deferral for missing providers, status notifier delivery on polling or interrupt events, and clean devm cleanup with no workqueue use-after-free.
