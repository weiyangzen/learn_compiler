# Research: sources/linux/tools/testing/selftests/bpf/urandom_read_lib1.c

## Purpose
`urandom_read_lib1.c` provides shared-library USDT and symbol-versioning targets for `urandom_read` selftests. It defines a semaphore-backed USDT and multiple versions of a library API.

## Important APIs/data structures
`urandlib_read_with_sema_semaphore` is a `.probes` semaphore variable. `urandlib_read_with_sema()` emits `STAP_PROBE3(urandlib, read_with_sema, ...)`. `urandlib_api_v1()` is marked as compatibility version `LIBURANDOM_READ_1.0.0`; `urandlib_api_v2()` is the default `LIBURANDOM_READ_2.0.0`; `urandlib_api_sameoffset()` is marked as both compat and default for a same-offset symbol-version scenario.

## Control flow
The USDT function emits one probe with its arguments. The versioned API functions return fixed values `1`, `2`, and `3` so callers/tracers can distinguish resolution paths.

## Dependencies
It depends on SystemTap `sdt.h`, libbpf internal symbol-versioning macros, compiler section attributes, and shared-library linker support.

## Integration points
`urandom_read.c` calls `urandlib_read_with_sema()`, `urandlib_api()`, the old compat alias, and `urandlib_api_sameoffset()`. BPF USDT and uprobe tests use these symbols to validate shared-library probes and versioned-symbol attach behavior.

## Risks
Symbol version annotations are linker-sensitive and can break if the object is not linked as expected. The semaphore variable name must match `sdt.h` conventions. Same-offset versioning is a narrow edge case and can be affected by compiler/linker optimization.

## Test/build signals
Build/link success confirms version scripts/macros and `.probes` section handling. Runtime signal is observed USDT events and successful calls returning the expected version-specific constants.
