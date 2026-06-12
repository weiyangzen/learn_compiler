# Research: sources/gcc/libsanitizer/tsan/tsan_preinit.cpp

## Purpose
This file arranges for `__tsan_init` to run at the earliest possible process-startup phase by placing it in the executable's `.preinit_array` when the target platform supports that mechanism.

## Important APIs/data structures
- The sole exported behavior is the static `preinit` pointer placed in `section(".preinit_array")` and initialized to `__tsan_init`.
- The compile-time gate is `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Control flow
When supported, the loader invokes the `.preinit_array` entry before normal constructors and before most instrumented user code. That early call path is important because `LazyInitialize` in `tsan_rtl.h` assumes preinit-based initialization can make instrumented code safe before regular execution starts.

## Dependencies
The file depends on `sanitizer_internal_defs.h` for the portability macro and on `tsan_interface.h` for the `__tsan_init` declaration.

## Integration points
`tsan_rtl.cpp` implements the initialization path reached by `__tsan_init`, and `tsan_rtl.h`'s `LazyInitialize` logic contains special-case comments that assume this preinit hook was used unless TSan is built as a shared library or the platform lacks `.preinit_array`.

## Risks
If preinit support is unavailable or the binary is linked in a way that drops the section, instrumented code may run before the runtime is ready. That can shift initialization onto slower lazy paths or cause early crashes around interceptors and shadow setup.

## Test/build signals
The file has a single, clear build signal: `SANITIZER_CAN_USE_PREINIT_ARRAY` must be true. The `used` attribute and dedicated section are also linker-facing signals that startup ordering, not ordinary code flow, is the whole reason this file exists.
