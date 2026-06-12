# Research: sources/linux/kernel/gcov/gcov.h

## Purpose
Declares the shared gcov subsystem contract between compiler-specific coverage backends and the generic debugfs/frontend code. It hides compiler-specific `struct gcov_info` layouts behind accessor and lifecycle functions.

## Important APIs/data structures
Defines gcda constants such as `GCOV_DATA_MAGIC`, `GCOV_TAG_FUNCTION`, `GCOV_TAG_COUNTER_BASE`, `GCOV_TAG_FOR_COUNTER()`, and `gcov_type`. Declares opaque `struct gcov_info`, backend accessors, `convert_to_gcda()`, event enum `GCOV_ADD`/`GCOV_REMOVE`, event functions, write helpers, counter lifecycle helpers, and `struct gcov_link` for companion symlink generation.

## Control flow
Backends register or unlink `gcov_info` records and notify the frontend with `gcov_event()`. The frontend iterates records using `gcov_info_next()`, queries metadata, duplicates or accumulates counters, and serializes through `convert_to_gcda()`.

## Dependencies
Includes module and type definitions, and declares external `gcov_events_enabled` and `gcov_lock`. It depends on backend files to provide all opaque operations and on `fs.c` to provide event handling.

## Integration points
Central integration point for GCC and Clang backends, module coverage events, and debugfs export. `gcov_link[]` lets each backend describe which source/object companion files should be linked next to generated gcda data.

## Risks
The header intentionally forbids generic direct access to `gcov_info`; any bypass would break compiler-version isolation. All implementations must agree on gcda serialization semantics and locking expectations. Mismatched `gcov_type` width or tag sizes would produce unreadable coverage output.

## Test/build signals
A successful build means selected backend and frontend satisfy all declarations. Runtime validation comes from gcda files readable by gcov/lcov, working reset and module unload paths, and no duplicate symbol conflicts between compiler backends.
