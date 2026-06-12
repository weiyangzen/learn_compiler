# Research: sources/linux/drivers/gpu/drm/i915/i915_perf_types.h

## Purpose
`i915_perf_types.h` defines the core state objects for i915 perf and OA streams. It separates data structure declarations from the large implementation file so other i915 code can inspect perf state, stream state, OA groups, and metric configurations.

## Important APIs/data structures
- `enum report_header`, `enum oa_type`, and perf group constants classify OA report headers, OAG/OAM unit types, and group indices.
- `struct i915_perf_regs` describes the register block used by an OA group: head, tail, buffer, context control, control, debug, status, base, and counter-format shift.
- `struct i915_oa_format` describes a UAPI OA format id, report size, OA unit type, and report header width.
- `struct i915_oa_reg` stores a single MMIO register/value pair for metric programming.
- `struct i915_oa_config` stores dynamic metric config identity, register arrays, sysfs attributes, `kref`, and RCU callback state.
- `struct i915_perf_stream_ops` abstracts stream operations: enable, disable, poll wait, blocking wait, read, and destroy.
- `struct i915_perf_stream` is per-fd runtime state. It stores the owning perf object, uncore, engine, mutex, sample flags/size, optional context, enable/preemption state, ops, OA config, pinned context id data, hrtimer, wait queue, OA buffer pointer state, NOA wait VMA, and polling period.
- `struct i915_oa_ops` stores generation-specific OA implementation hooks.
- `struct i915_perf_group`, `struct i915_perf_gt`, and `struct i915_perf` hold per-OA-unit, per-GT, and device-wide perf state.

## Control flow
- This file contains no functions. It defines the state that `i915_perf.c` mutates through open, enable, read, config, close, add/remove config, init, register, and fini flows.
- Locking expectations are documented in comments: stream operations use `stream->lock`, OA buffer head/tail use `oa_buffer.ptr_lock`, config idr uses `metrics_lock`, and group ownership uses GT perf locks.

## Dependencies
- Includes Linux atomic, device, hrtimer, llist, poll, sysfs, uuid, wait queue, and type headers.
- Includes i915 UAPI and internal GT/SSEU/register/uncore/wakeref headers.
- Forward declares DRM/i915/GEM/context/VMA/engine objects to keep dependencies manageable.

## Integration points
- `i915_perf.h` includes this file for public internal declarations.
- `i915_perf.c` is the main producer/consumer of these fields.
- Other GT/context code can inspect `engine->oa_group`, `gt->perf`, or call helpers declared in `i915_perf.h` that operate on these types.
- `i915_query.c` uses `struct i915_oa_config` and `struct i915_oa_reg` when returning perf configuration data to userspace.

## Risks
- Several fields are concurrency-sensitive. Misusing `exclusive_stream`, OA buffer pointers, config idr entries, or `enabled` state outside the intended locks can race stream close, hrtimer callbacks, or config removal.
- The OA buffer state tracks hardware pointers with software head/tail copies; incorrect assumptions about alignment or report size can corrupt readout.
- `struct i915_perf` has platform hook tables and format masks. Missing initialization leaves perf disabled or partly advertised.
- Comments define important ownership contracts; violations may not be caught at compile time.

## Test/build signals
- Build success checks compatibility with GT, uncore, UAPI, and Linux primitives.
- Runtime tests should exercise stream open/read/close, dynamic config lifetime across removal, multi-GT group initialization, and hrtimer/poll behavior.
- Lockdep and KCSAN-style testing are relevant because stream reads, hrtimers, sysfs/config updates, and close paths share state.
