# Research: sources/linux/drivers/block/drbd/drbd_polymorph_printk.h

## Purpose

This header provides DRBD-specific logging and assertion macros that attach resource, connection, peer-device, or device identity to kernel log output. Its main job is to let call sites write `drbd_err(obj, ...)` or `dynamic_drbd_dbg(obj, ...)` once and have the preprocessor choose the correct prefix format based on the static type of `obj`.

## Important APIs/Data Structures

- `drbd_printk(level, obj, fmt, args...)`: central type-dispatched logging macro. It chooses among `drbd_device`, `drbd_resource`, `drbd_connection`, and `drbd_peer_device` object types using `__builtin_choose_expr` and `__builtin_types_compatible_p`.
- `dynamic_drbd_dbg(obj, fmt, args...)`: dynamic-debug variant that preserves the same object-aware prefixing but routes through `DEFINE_DYNAMIC_DEBUG_METADATA`, `DYNAMIC_DEBUG_BRANCH`, and `__dynamic_pr_debug`.
- Object-specific prefix helpers:
  - `__drbd_printk_drbd_device_*`
  - `__drbd_printk_drbd_peer_device_*`
  - `__drbd_printk_drbd_resource_*`
  - `__drbd_printk_drbd_connection_*`
- Severity wrappers: `drbd_emerg`, `drbd_alert`, `drbd_crit`, `drbd_err`, `drbd_warn`, `drbd_notice`, `drbd_info`.
- Assertion helpers:
  - `D_ASSERT(x, exp)`: logs a hard assertion failure with context.
  - `expect(x, exp)`: evaluates to a boolean and rate-limits assertion logging through `drbd_ratelimit()`.
- Error stubs:
  - `drbd_printk_with_wrong_object_type()`
  - `drbd_dyn_dbg_with_wrong_object_type()`
  These make unsupported object types fail at compile time or link time instead of silently mis-formatting logs.

## Control Flow

Logging is entirely macro-driven. A call such as `drbd_err(connection, "...")` expands into a cascade of `__builtin_choose_expr` checks. The matching branch prepares local aliases like `__r` or `__d`, builds a prefixed format string such as `"drbd %s/%u drbd%u: "`, and invokes `printk()` or `__dynamic_pr_debug()` with the correct argument tuple.

When dynamic debug is disabled at kernel-config level, the header replaces the dynamic debug primitives with no-op-compatible definitions. That keeps call sites buildable without requiring callers to special-case `CONFIG_DYNAMIC_DEBUG`.

Assertions follow the same pattern: `D_ASSERT` logs immediately on failure, while `expect` returns the tested boolean and only emits logs when `drbd_ratelimit()` allows it.

## Dependencies

- Kernel logging interfaces: `printk`, `KERN_*`, ratelimit state helpers, and dynamic debug hooks.
- DRBD object layouts: the macros dereference fields such as `resource->name`, `device->vnr`, and `device->minor`, so they depend on the exact member names in DRBD core structs.
- GCC/Clang GNU C extensions: `typeof`, statement expressions, variadic macros, `__builtin_choose_expr`, and `__builtin_types_compatible_p`.

## Integration Points

- This header is a shared observability layer for the rest of DRBD. Any source file that includes it can emit consistently prefixed logs without manually threading resource names or minors through every call.
- `dynamic_drbd_dbg` integrates with the kernel dynamic-debug subsystem when enabled, but degrades cleanly to a compiled-out path otherwise.
- `expect` and `D_ASSERT` integrate with DRBD runtime validation paths and can be used in hot paths because rate limiting is built in for the softer assertion form.

## Risks

- The implementation is tightly coupled to DRBD struct member names. Renaming fields such as `resource`, `name`, `vnr`, or `minor` in core structs will break logging macro expansion.
- The type dispatch only recognizes four pointer types. Passing wrapper types, void pointers, or other pointer aliases will hit the "wrong object type" path.
- Because this is macro-heavy GNU C, portability to non-kernel compilers or stricter language modes is low.
- Dynamic debug fallback intentionally compiles debug logging away when `CONFIG_DYNAMIC_DEBUG` is unset, so developers may expect runtime toggles that are not actually available in that build.

## Test/Build Signals

- Compile-time signal: the header intentionally uses `__builtin_types_compatible_p` and wrong-type stubs to catch unsupported object types during build/link.
- Configuration signal: the `#if !defined(CONFIG_DYNAMIC_DEBUG)` block shows that behavior differs materially across kernel configs.
- Runtime signal: `drbd_ratelimit()` and `expect()` indicate the file is designed for repeated assertion use without flooding the log.
- There are no standalone tests in this header; the main validation mechanism is successful inclusion and compilation from DRBD call sites.
