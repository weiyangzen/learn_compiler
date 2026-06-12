# Research: sources/gcc/libsanitizer/include/system/linux/perf_event.h

## Purpose
This wrapper shields libsanitizer from the absence of `<linux/perf_event.h>` in older Linux header sets while still letting code compile.

## Important APIs/data structures
- It includes `<linux/version.h>`.
- For kernel headers 2.6.32 or newer, it forwards to `#include_next <linux/perf_event.h>`.
- Otherwise it defines `perf_event_attr` as `__sanitizer_perf_event_attr`, effectively avoiding accidental direct use of the real kernel type name.

## Control flow
The file is entirely preprocessor-driven: native include on new systems, fallback type-name substitution on old systems.

## Dependencies
It depends on kernel version macros and, when available, the native perf event header.

## Integration points
This wrapper is an integration shim for sanitizer code that conditionally touches perf events. It lets sources compile even when the platform lacks the modern kernel header.

## Risks
The fallback does not provide a real struct definition, so it only works if downstream code avoids requiring the actual layout on unsupported systems. That makes it a compile-time compatibility aid, not a functional emulation.

## Test/build signals
The useful signal is whether older-host builds avoid type-name collisions and missing-header errors. There is no standalone runtime path in this file.
