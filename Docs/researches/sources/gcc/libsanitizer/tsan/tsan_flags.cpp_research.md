# Research: sources/gcc/libsanitizer/tsan/tsan_flags.cpp

## Purpose
Initializes, registers, parses, and validates TSan runtime flags, while also overriding some common sanitizer defaults and optionally coordinating with UBSan flag parsing.

## Important APIs/Data Structures
- `__tsan_default_options()` weak default hook.
- `Flags::SetDefaults()`
- `RegisterTsanFlags(...)`
- `InitializeFlags(...)`
- Apple-only `FlagHandler<LockDuringWriteSetting>` specialization.

## Control Flow
Initialization starts by copying and overriding common sanitizer defaults, including symbolizer settings, exit code, and `intercept_tls_get_addr`. It then resets TSan-specific flags from `tsan_flags.inc`, registers both TSan and common flags with `FlagParser`, optionally initializes UBSan flags, parses defaults and environment overrides, and finally validates derived settings such as `report_bugs` implications and `io_sync` bounds before finalizing common flags.

## Dependencies
Depends on sanitizer flag parser/common flags infrastructure, TSan runtime and interface headers, TSan memory management, and optionally UBSan flag registration when TSan is built with UBSan support.

## Integration Points
Runs during TSan startup and provides the configuration backbone for interceptors, reporting, history size, I/O synchronization modeling, suppressions, and Apple-specific log-locking behavior.

## Risks
Flag ordering matters: defaults, frontend overrides, and environment parsing are layered deliberately. Incorrect common-flag overrides or validation rules can alter core runtime behavior globally. The weak default-options hook also means frontend code can silently change startup policy.

## Test/Build Signals
Signals include successful parsing of `TSAN_OPTIONS`, rejection of invalid `io_sync` values, and expected startup behavior in tests that vary report suppression, deadlock detection, and Apple write-locking policy.
