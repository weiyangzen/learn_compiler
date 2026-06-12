# Research: sources/gcc/libsanitizer/include/sanitizer/scudo_interface.h

## Purpose
This is the public control surface for the Scudo allocator runtime. It lets an embedding application supply defaults, adjust RSS enforcement, and request allocator statistics.

## Important APIs/data structures
- `__scudo_default_options()` returns a user-supplied options string.
- `__scudo_set_rss_limit(size_t LimitMb, int HardLimit)` updates soft or hard RSS limits at runtime.
- `__scudo_print_stats()` emits allocator statistics covering primary and secondary allocators.
- There are no structs or enums; the interface is a small function ABI.

## Control flow
The file has no executable logic. Intended control flow is operational: the runtime reads defaults during startup, callers may update RSS policy later, and statistics can be dumped on demand for debugging or observability.

## Dependencies
The header depends on `sanitizer/common_interface_defs.h` for exported C ABI definitions. Comments reference `scudo_flags.h`, which implies the returned option string must match internal flag parsing expectations in the runtime.

## Integration points
It integrates with applications embedding Scudo, operational tooling that wants allocator telemetry, and policy code that wants to tighten or remove RSS caps at runtime.

## Risks
The header explicitly warns that RSS-limit parameters should be trusted, which means misuse can become a security or availability problem. Because the API is string-driven for defaults, malformed option strings also shift failures into runtime parsing.

## Test/build signals
This header is shaped like a stable public ABI: include guard, C linkage, and `SANITIZER_CDECL`. The listed subset does not include direct tests, so the main build signal is that it is a standalone interface file rather than implementation code.
