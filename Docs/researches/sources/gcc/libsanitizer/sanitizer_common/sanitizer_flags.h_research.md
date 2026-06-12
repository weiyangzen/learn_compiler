# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_flags.h

## Purpose
This header declares the shared configuration surface used by all sanitizer runtimes.

## Important APIs/Data Structures
- `enum HandleSignalMode { kHandleSignalNo, kHandleSignalYes, kHandleSignalExclusive }`
- `struct CommonFlags`, whose fields are injected from `sanitizer_flags.inc`
- Global accessors and mutators: `common_flags()`, `SetCommonFlagsDefaults()`, `OverrideCommonFlags(...)`
- Parsing/initialization hooks: `RegisterCommonFlags`, `RegisterIncludeFlags`, `InitializeCommonFlags`, `InitializePlatformCommonFlags`

## Control Flow
The header's logic is lightweight:
- it materializes `CommonFlags` by re-expanding `sanitizer_flags.inc`
- it exposes inline wrappers around the global singleton
- it leaves parsing and initialization to `sanitizer_flags.cpp`

## Dependencies
- `sanitizer_internal_defs.h` for the integer and attribute types used by flag fields and APIs

## Integration Points
Any sanitizer that wants the common option set includes this header. Tool-specific code can override defaults via `OverrideCommonFlags` before parsing startup options.

## Risks
- The singleton name `common_flags_dont_use` reflects a fragile global-state pattern; callers can still mutate it indirectly.
- Field layout depends entirely on the macro table in `sanitizer_flags.inc`, so source compatibility is macro-driven.

## Test/Build Signals
- The header and `.inc` file are tightly coupled; build breakage surfaces quickly if the macro contract changes.
- The inline wrappers indicate the common flags are expected to be initialized very early and accessed globally thereafter.
