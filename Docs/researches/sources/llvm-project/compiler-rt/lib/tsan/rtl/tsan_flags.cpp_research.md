# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_flags.cpp

## Purpose
Initializes, registers, parses, and validates ThreadSanitizer runtime flags.

## Important APIs/Data Structures
Important APIs are weak `__tsan_default_options`, `Flags::SetDefaults`, `RegisterTsanFlags`, and `InitializeFlags`; Apple also specializes flag parsing/formatting for `LockDuringWriteSetting`.

## Control Flow
Initialization sets common sanitizer defaults, applies TSan defaults from `tsan_flags.inc`, parses default options, environment options, and UBSan options when present, adjusts dependent report flags, initializes common flags, prints help if requested, and validates `io_sync`.

## Dependencies
Depends on sanitizer flag parser/common flags/libc, TSan flags/runtime/mman/interface, and UBSan flags when embedded.

## Integration Points
This is the central configuration path used during TSan startup, including Go-specific common flag overrides.

## Risks
Invalid `io_sync` is fatal. Disabling `report_bugs` silently disables related reports. Frontend default options can override runtime defaults before environment parsing.

## Test/Build Signals
Runtime signals are parsed `TSAN_OPTIONS`, help output, unrecognized flag reporting at verbosity, and expected defaults in tests.
