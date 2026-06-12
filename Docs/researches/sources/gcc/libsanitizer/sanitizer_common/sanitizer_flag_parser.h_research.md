# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_flag_parser.h

## Purpose
This header defines the typed handler and parser interfaces used to register and decode sanitizer runtime flags.

## Important APIs/Data Structures
- `FlagHandlerBase` abstract interface with `Parse` and `Format`
- `template <typename T> class FlagHandler`
- Specializations for `bool`, `HandleSignalMode`, `const char *`, `int`, `uptr`, and `s64`
- `ParseBool`
- `class FlagParser` with the registration and parsing entry points
- `RegisterFlag(...)` helper that allocates handlers from the global low-level allocator

## Control Flow
Most behavior is inline and type-driven:
- each `FlagHandler<T>::Parse` specialization converts a string into a typed field
- `Format` specializations render current values for help output
- `RegisterFlag` constructs a handler and hands it to `FlagParser::RegisterHandler`
The non-inline parsing state machine lives in `sanitizer_flag_parser.cpp`.

## Dependencies
- `sanitizer_common.h` for allocator and runtime support
- `sanitizer_internal_defs.h` for integer typedefs
- `sanitizer_libc.h` for parsing and formatting helpers

## Integration Points
`sanitizer_flags.cpp` uses `RegisterFlag` to bind every field from `CommonFlags`. The help printer relies on `Format` to surface current values in user-visible diagnostics.

## Risks
- String flags store raw pointers to parsed buffers rather than making deep semantic copies beyond parser-owned storage.
- Type coverage is explicit; adding new flag field types requires new specializations or custom handlers.

## Test/Build Signals
- Invalid typed values produce immediate error messages in the specialization that rejects them.
- `kMaxFlags = 200` is a built-in scale limit enforced by the implementation.
