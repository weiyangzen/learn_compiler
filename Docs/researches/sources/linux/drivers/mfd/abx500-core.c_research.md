# Research: sources/linux/drivers/mfd/abx500-core.c

## Purpose
`abx500-core.c` is the generic register-access dispatch layer for the ST-Ericsson ABX500 mixed-signal IC family. It lets chip-specific MFD cores register operation callbacks and lets child devices access registers, pages, chip ID, startup events, and startup IRQ state through exported ABX500 APIs.

## Important APIs and Data Structures
- `struct abx500_device_entry` stores a device pointer and a copy of `struct abx500_ops`.
- `abx500_list` is the global registry of devices and operations.
- Exported registration APIs are `abx500_register_ops()` and `abx500_remove_ops()`.
- Exported dispatch APIs include register set/get, page get, mask-and-set, chip ID, event startup state, and startup IRQ enabled queries.
- `lookup_ops()` searches the registry for an exact parent-device match.

## Control Flow
Chip-specific cores call `abx500_register_ops()` with their parent device and operation table. Child drivers call exported functions with their own device; each function looks up `dev->parent` in the registry and delegates to the matching callback when present. If no callback is registered or the operation is unsupported, the functions return `-ENOTSUPP`.

`abx500_remove_ops()` walks the list and removes entries matching a device.

## Dependencies
- Enabled by `ABX500_CORE`.
- Uses Linux list APIs, devm allocation, exported symbols, and `linux/mfd/abx500.h`.
- Consumed by `ab8500-core.c`, `ab8500-sysctrl.c`, and AB8500-family child drivers.

## Integration Points
- AB8500 registers `ab8500_ops` through this layer.
- Children are expected to pass their device pointer so `dev->parent` resolves to the registered MFD parent.
- The dispatch API hides the underlying transport, such as PRCMU ABB access for AB8500.

## Risks
- `abx500_list` is global and unprotected; concurrent register/remove/lookup could race.
- `devm_kzalloc()` ties entry storage to the parent device, but `list_del()` does not reinitialize or free explicitly; correctness depends on devm lifetime and no stale lookups.
- The exact parent-device match can fail if child device hierarchy changes.
- Unsupported operations return `-ENOTSUPP`, which callers must handle distinctly from bus errors.

## Test and Build Signals
- Build with `CONFIG_ABX500_CORE=y`.
- Tests should register a fake ops table, verify each exported dispatch path, remove ops, and check `-ENOTSUPP` behavior after removal or for NULL callbacks.
- Integration validation should confirm AB8500 children can use this API after `ab8500-core.c` registers operations.
