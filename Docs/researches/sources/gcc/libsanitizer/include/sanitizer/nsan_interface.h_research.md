# Research: sources/gcc/libsanitizer/include/sanitizer/nsan_interface.h

## Purpose
This header exposes the public C ABI for NSan. It is a narrow client-facing interface for configuring the runtime and for explicitly dumping or checking NSan shadow state from instrumented or debugging code.

## Important APIs/data structures
- `__nsan_default_options()` lets an application supply default runtime flags as a string.
- `__nsan_dump_shadow_mem()` prints shadow metadata for a range of application bytes, including type tags and value positions.
- `__nsan_dump_float`, `__nsan_dump_double`, `__nsan_dump_longdouble` force value dumps for scalar FP types.
- `__nsan_check_float`, `__nsan_check_double`, `__nsan_check_longdouble` force explicit runtime validation of scalar FP values.
- There are no structs in this file; the ABI is function-only and wrapped in `extern "C"`.

## Control flow
There is no implementation logic here. Control flow is entirely delegated into the NSan runtime linked behind these symbols. The only sequencing implied by the header is: user code may provide options first, then the runtime and instrumentation can call dump/check entry points as needed.

## Dependencies
The file depends on `sanitizer/common_interface_defs.h` for `size_t` and calling-convention/visibility macros. The comments show that some arguments, especially `reserved` in `__nsan_dump_shadow_mem`, are intended to be driven by instrumentation rather than handwritten callers.

## Integration points
The integration surface is intentionally small: compiler-inserted instrumentation, user debugging helpers, and runtime option plumbing. This header is consumed by external code, not by internal allocator or platform layers.

## Risks
The ABI is scalar-only for explicit dump/check helpers, so vectorized FP cases are currently unsupported and called out by `FIXME` comments. `__nsan_dump_shadow_mem` also exposes low-level shadow layout concepts that can become confusing if tooling and instrumentation diverge.

## Test/build signals
This header has no standalone build rules in the listed subset. The main signal is ABI stability: it is guarded by include guards, uses C linkage, and is structured as a public installed interface rather than an internal implementation file.
