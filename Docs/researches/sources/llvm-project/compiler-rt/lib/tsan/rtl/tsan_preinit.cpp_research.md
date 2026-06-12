# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_preinit.cpp

## Purpose
This file arranges for `__tsan_init` to run very early in process startup when the platform supports `.preinit_array`. Early initialization reduces the chance that instrumented code or interceptors run before the TSan runtime is ready.

## Important APIs/Data Structures
The important symbol is the static `preinit` pointer placed in the `.preinit_array` section and initialized to `__tsan_init`. `__tsan_init` is declared through `tsan_interface.h`.

## Control Flow
There is no explicit function body. The platform loader invokes entries in `.preinit_array` before normal constructors, causing `__tsan_init` to execute.

## Dependencies
The file depends on `sanitizer_common/sanitizer_internal_defs.h` for `SANITIZER_CAN_USE_PREINIT_ARRAY` and on `tsan_interface.h` for the initializer symbol.

## Integration Points
`LazyInitialize` in `tsan_rtl.h` relies on preinit availability to avoid repeated runtime initialization checks in normal builds. Main executable linking with `-fsanitize=thread` pulls in this section.

## Risks
The mechanism only exists when `SANITIZER_CAN_USE_PREINIT_ARRAY` is true. Shared-library use and platforms without preinit support still need lazy initialization. Linker or loader behavior around `.preinit_array` is therefore a startup-sensitive integration point.

## Test/Build Signals
Signals include early `__tsan_init` execution before global constructors, successful link of sanitized executables, and fallback lazy initialization tests on platforms or configurations that cannot use preinit arrays.
