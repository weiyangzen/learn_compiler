# Research: sources/llvm-project/compiler-rt/lib/asan/asan_flags.cpp

## Purpose
This file initializes, parses, and validates ASan runtime flags, including coordination with common sanitizer, LSan, and UBSan flags.

## Important APIs/Data Structures
The global `asan_flags_dont_use_directly` backs `flags()`. `Flags::SetDefaults()`, `RegisterAsanFlags()`, `InitializeDefaultFlags()`, `ProcessFlags()`, and `InitializeFlags()` form the main API. A weak `__asan_default_options()` supplies user defaults.

## Control Flow
Initialization sets common defaults, applies ASan defaults from `asan_flags.inc`, registers parsers, then parses options in priority order: compile-time `ASAN_DEFAULT_OPTIONS`, `__asan_default_options()`, tool default hooks for UBSan/LSan, then environment variables. `ProcessFlags()` normalizes redzones and quarantine sizes, validates power-of-two constraints, enables init-order checking for strict mode, and warns about inconsistent string interception options.

## Dependencies
It includes activation, internal interface, stack constants, LSan/UBSan flag modules, sanitizer flag parser, common flags, and Windows weak-function registration support.

## Integration Points
Allocator, fake stack, interceptors, globals, and runtime startup read these flags. On Windows, callbacks reprocess weak default-option symbols when user modules register them late.

## Risks
Parsing order is observable. Conflicting quarantine flags are fatal. Platform support for leak detection and strict init order is conditional, so default changes can break tests on specific targets.

## Test/Build Signals
Flag parser tests should cover precedence, validation failures, deprecation behavior, Windows weak defaults, and warnings for `replace_str=0` with string interceptors enabled.
