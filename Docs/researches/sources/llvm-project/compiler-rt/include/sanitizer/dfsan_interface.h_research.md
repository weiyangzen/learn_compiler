# Research: sources/llvm-project/compiler-rt/include/sanitizer/dfsan_interface.h

## Purpose

This header defines the public DataFlowSanitizer interface. It lets clients create, combine, inspect, clear, and report taint labels and origins, and it exposes callback hooks used to observe tainted writes, tainted control flow, and tainted data reaching functions.

## Important APIs/Data Structures

- `dfsan_label` is an 8-bit label type used to represent taint labels.
- `dfsan_origin` is a 32-bit origin identifier used when origin tracking is enabled.
- Callback types:
  - `dfsan_write_callback_t` observes `write(fd, buf, count)` calls before the write executes.
  - `dfsan_conditional_callback_t` observes tainted conditional expressions.
  - `dfsan_reaches_function_callback_t` observes tainted data reaching function entry or load sites and carries source location/function metadata.
- Label APIs: `dfsan_union`, `dfsan_set_label`, `dfsan_add_label`, `dfsan_get_label`, `dfsan_read_label`, and `dfsan_has_label`.
- Origin APIs: `dfsan_get_origin`, `dfsan_read_origin_of_first_taint`, `dfsan_get_init_origin`, and `dfsan_get_track_origins`.
- Lifecycle and signal-state APIs: `dfsan_flush`, `dfsan_get_labels_in_signal_conditional`, and `dfsan_get_labels_in_signal_reaches_function`.
- Hook APIs: `dfsan_set_write_callback`, `dfsan_set_conditional_callback`, `dfsan_set_reaches_function_callback`, `dfsan_weak_hook_memcmp`, and `dfsan_weak_hook_strncmp`.
- Reporting APIs: `dfsan_print_origin_trace`, `dfsan_print_origin_id_trace`, `dfsan_sprint_origin_trace`, `dfsan_sprint_origin_id_trace`, and `dfsan_sprint_stack_trace`.
- In C++, a template overload `dfsan_set_label(dfsan_label label, T &data)` labels arbitrary typed objects by address and `sizeof(T)`.

## Control Flow

The normal dataflow sequence is:

1. Client code labels memory or objects with `dfsan_set_label` or adds labels with `dfsan_add_label`.
2. Instrumented execution propagates labels through values and memory.
3. Client code queries labels and origins with the read/get APIs, or combines labels explicitly with `dfsan_union`.
4. Optional callbacks fire when enabled by compiler/runtime flags such as `-dfsan-conditional-callbacks=true` or `-dfsan-reaches-function-callbacks=1`.
5. Origin traces can be printed or formatted into caller-owned buffers for diagnostics.
6. `dfsan_flush` resets shadow state for a process, with a documented race caveat if other threads are concurrently working with tainted data.

Signal-handler paths avoid invoking hard-to-make-safe callbacks directly; instead, labels seen in signal-handler conditionals or reaches-function events are accumulated globally and exposed by getter APIs.

## Dependencies

The header includes `<sanitizer/common_interface_defs.h>` for `SANITIZER_CDECL`, plus `<stddef.h>` and `<stdint.h>` for size and fixed-width integer types. It uses C linkage for the public ABI and adds only the typed `dfsan_set_label` convenience overload under `__cplusplus`.

## Integration Points

DFSan-instrumented application code uses this header to seed and inspect taint. Fuzzers can define weak hooks for comparison functions to guide input mutation from tainted operands. Runtime instrumentation integrates with callbacks only when the relevant DFSan options are enabled. Diagnostics and test frameworks can capture origin and stack traces through the `sprint` APIs without relying on stderr parsing.

## Risks

- `dfsan_label` is only 8 bits, so code must treat labels as compact runtime-managed values rather than arbitrary unbounded identifiers.
- `dfsan_flush` is not thread-isolated; concurrent taint writes can repopulate shadow after a flush.
- Callback behavior depends on instrumentation flags. Registering a callback is not sufficient if the binary was not built with the matching DFSan callback instrumentation.
- Signal-handler callback behavior is intentionally indirect, so tools expecting immediate callbacks in signal contexts will miss events unless they query the accumulated label APIs.
- Origin APIs print nothing or return limited information when origin tracking is disabled or data is untainted.
- Buffer-return APIs use truncation semantics: a return value greater than or equal to the buffer size means output was truncated.

## Test/Build Signals

- The include guard is `DFSAN_INTERFACE_H`.
- C and C++ compile tests should verify the C ABI declarations and the C++ template overload.
- Link tests require a DFSan runtime that provides the declared symbols.
- Runtime tests should cover label set/add/read/union behavior, origin tracking modes `0`, `1`, and `2`, callback registration under matching compiler flags, signal-label accumulation, and truncation handling for `dfsan_sprint_*` APIs.
