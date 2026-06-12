# Research: sources/gcc/libsanitizer/lsan/lsan_flags.inc

## Purpose
This file is the single-source flag table for LeakSanitizer runtime options. It defines the fields that become members of `Flags`, default values, and registration metadata once included under different `LSAN_FLAG` macro definitions.

## Important APIs/data structures
- Reporting flags: `report_objects`, `resolution`, `max_leaks`.
- Root-set controls: `use_globals`, `use_stacks`, `use_registers`, `use_tls`, `use_root_regions`, `use_ld_allocations`.
- Scan heuristics and diagnostics: `use_unaligned`, `use_poisoned`, `use_detached`, `log_pointers`, `log_threads`, `tries`, `suppressions`, `thread_suspend_fail`.

## Control flow
There is no runtime control flow here; the file is a macro payload. Depending on the includer, each row becomes a struct field, a default assignment, or a `RegisterFlag` call.

## Dependencies
It requires the includer to define `LSAN_FLAG(Type, Name, DefaultValue, Description)`. In practice that comes from `lsan_common.h` and `lsan_common.cpp`.

## Integration points
Changing this file changes the public `LSAN_OPTIONS` surface exposed by the common engine. The `thread_suspend_fail` behavior directly affects how `lsan_common.cpp` reacts when not all threads can be suspended.

## Risks
These flags materially change soundness. For example, disabling `use_globals` or `use_tls`, enabling `use_unaligned`, or forcing `use_detached` can all shift the false-positive/false-negative balance significantly. The `use_ld_allocations` flag is explicitly deprecated in its description, which signals future compatibility churn.

## Test/build signals
The file is compile-time data only, but it is a strong runtime-contract signal: every flag here must be kept consistent with parser defaults and user documentation. The text descriptions also show intended test coverage areas, especially around thread suspension and pointer scanning heuristics.
