# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_flags.inc

## Purpose
This include file is the single declarative list of common sanitizer flags. It is designed for multi-pass inclusion so the same flag inventory can generate struct fields, defaults, and parser registrations.

## Important APIs/Data Structures
- `COMMON_FLAG(Type, Name, DefaultValue, Description)` entries for runtime behavior such as symbolization, logging, signal handling, leak detection, coverage, string interceptors, memory limits, and Fuchsia-specific markup
- The file assumes `COMMON_FLAG` is defined by the including translation unit

## Control Flow
There is no runtime control flow here. The control flow is build-time macro expansion:
- `sanitizer_flags.h` expands entries into `CommonFlags` fields
- `sanitizer_flags.cpp` expands the same entries into default assignments and parser registrations
- `#error` fires if `COMMON_FLAG` is not defined before inclusion

## Dependencies
- Platform macros such as `SANITIZER_APPLE`, `SANITIZER_ANDROID`, `SANITIZER_FUCHSIA`, `SANITIZER_ARM`, and `SANITIZER_WORDSIZE`
- The `HandleSignalMode` enum from `sanitizer_flags.h`

## Integration Points
This file is the shared schema for sanitizer configuration. Every change here affects startup parsing, default values, and the in-memory `CommonFlags` layout simultaneously.

## Risks
- The file is effectively an ABI description for `CommonFlags`; reordering or changing field types has broad downstream impact.
- Several defaults encode platform assumptions directly in macros, so portability bugs can originate here.

## Test/Build Signals
- Strong build signal: `#error "Define COMMON_FLAG prior to including this file!"`
- Review signal: descriptions are user-facing documentation, so mismatches between text and behavior are possible without dedicated tests.
