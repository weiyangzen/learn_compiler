# Research: sources/linux/drivers/base/regmap/regmap.c

## Purpose

`regmap.c` is the main implementation of the Linux register-map abstraction. It builds `struct regmap` instances from bus/config descriptions, normalizes register/value formatting, enforces access policy, mediates cache behavior, and exposes the common read/write/update/bulk/field APIs that higher-level drivers call instead of open-coding bus transactions.

## Important APIs/Data Structures

- `struct regmap` is the central state carrier. This file initializes its lock callbacks, format callbacks, bus hooks, cache configuration, async queues, range tree, debugfs/tracing state, and device attachment data.
- `struct regmap_config` supplies bus-independent policy: register/value widths, stride, endianness, access tables, locking mode, cache type, no-increment rules, and callback overrides.
- `struct regmap_bus` supplies bus-dependent operations such as `read`, `write`, `reg_read`, `reg_write`, `async_write`, maximum raw transfer sizes, and default endianness.
- `struct regmap_field` wraps a `(reg, mask, shift)` view over a register, with helpers such as `regmap_field_read()`, `regmap_field_update_bits_base()`, `regmap_fields_read()`, and `regmap_fields_update_bits_base()`.
- Exported policy helpers include `regmap_writeable()`, `regmap_readable()`, `regmap_volatile()`, `regmap_precious()`, `regmap_writeable_noinc()`, and `regmap_readable_noinc()`.
- Lifecycle APIs include `__regmap_init()`, `__devm_regmap_init()`, `regmap_attach_dev()`, `regmap_exit()`, `regmap_reinit_cache()`, `dev_get_regmap()`, and `regmap_get_device()`.
- I/O APIs include `regmap_write()`, `regmap_write_async()`, `regmap_bulk_write()`, `regmap_read()`, `regmap_read_bypassed()`, `regmap_raw_read()`, `regmap_noinc_read()`, `regmap_register_patch()`, and `regmap_async_complete()`.

## Control Flow

- Initialization starts in `__regmap_init()`. It validates the config, allocates the map, chooses a locking strategy (`mutex`, `spinlock`, `raw_spinlock`, hardware lock, or no-op lock), computes formatting sizes, selects bus access paths, resolves register/value endianness, installs parse/format functions, sets access tables, initializes async queues, and sets up optional cache/range infrastructure.
- Device-managed initialization layers on top through `__devm_regmap_init()` and `regmap_attach_dev()`, which hook debugfs and devres so callers can recover the map later with `dev_get_regmap()`.
- Write paths funnel through `_regmap_write()` and `_regmap_raw_write_impl()`. Those paths check register alignment and access permissions, optionally update the cache first, handle paged/ranged windows, format buffers, choose single-register vs bulk/raw writes, and emit tracepoints on success.
- Read paths funnel through `_regmap_read()` and `_regmap_raw_read()`. They enforce alignment and readability, decide between cache-backed and direct-hardware access, read raw blocks in chunks when possible, parse returned bytes into native integers, optionally repopulate the cache, and trace cache/hardware reads separately.
- Bulk and no-increment helpers (`regmap_bulk_write()`, `regmap_raw_read()`, `regmap_noinc_read()`) decide whether the bus can handle block operations directly or whether the file must iterate element-by-element.
- Bit update helpers perform read/modify/write cycles or bus-native `reg_update_bits` operations when available. Field APIs are thin wrappers that project those operations onto masks and per-port offsets.
- Async flow is split between issuing writes (`regmap_write_async()`, internal async list management) and completion (`regmap_async_complete_cb()`, `regmap_async_complete()`), with a waitqueue used to block until the async list empties.
- Shutdown is handled by `regmap_exit()`, which tears down cache/debugfs/range/devres state and frees allocations.

## Dependencies

- Relies on internal regmap helpers from `internal.h` and regcache/debugfs code that is not in this file.
- Uses Linux device model primitives (`struct device`, devres, firmware node properties) to infer endianness and attach maps to devices.
- Uses kernel synchronization and memory primitives (`mutex`, spinlocks, hardware spinlocks, waitqueues, rbtrees, kmalloc/kzalloc`).
- Uses the trace definitions from `sources/linux/drivers/base/regmap/trace.h` for visibility into register and cache activity.

## Integration Points

- Bus backends plug in through `struct regmap_bus`; device drivers call the exported regmap APIs and remain insulated from bus framing details.
- Firmware properties such as `big-endian`, `little-endian`, and `native-endian` influence value endianness during `__regmap_init()`.
- Debugfs and tracepoints are initialized here, so observability of regmap traffic depends directly on this file.
- Cache synchronization and patch registration make this file a bridge between hardware defaults, cached defaults, and late fixup sequences from client drivers.

## Risks

- The file is policy-dense: lock selection, cache semantics, range/window translation, and bus formatting all interact. A regression in one branch can affect a large class of drivers.
- `cache_only` and `cache_bypass` are stateful flags. Callers that combine bypassed reads, async writes, and patches rely on these paths restoring state correctly.
- Endianness and packed register/value format selection are error-prone because failures only appear on specific buses or devices with uncommon bit widths.
- No-increment reads/writes intentionally bypass normal cache assumptions; incorrect use can silently return stale data or reject valid FIFO-like devices.
- Async completion uses shared list/waitqueue state; callback ordering bugs would surface as hangs or missed error propagation.

## Test/Build Signals

- The file exports a large API surface (`EXPORT_SYMBOL_GPL` throughout), which is a build-time signal that many drivers link against it.
- It embeds `CREATE_TRACE_POINTS` and depends on `trace.h`, so tracepoint generation must succeed for the file to build.
- Its direct property-array helpers are exercised indirectly by software-node/property infrastructure, including the listed `property-entry-test.c`.
- No dedicated tests live in this file; confidence mainly comes from wide subsystem usage, traceability, and any regmap client tests elsewhere in the tree.
