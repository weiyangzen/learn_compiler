# Research: sources/gcc/libsanitizer/asan/asan_flags.cpp

## Purpose
This file initializes, parses, validates, and on Windows reprocesses ASan runtime flags. It defines how default values are established and how compile-time options, weak default-option hooks, and environment variables combine into the live runtime configuration.

## Important APIs/Data Structures
The main global is `asan_flags_dont_use_directly`, accessed through `flags()`. Key functions are `Flags::SetDefaults`, `RegisterAsanFlags`, `InitializeDefaultFlags`, `ProcessFlags`, and `InitializeFlags`. Supporting logic includes `MaybeUseAsanDefaultOptionsCompileDefinition`, `DisplayHelpMessages`, and Windows-only weak-function registration callbacks.

## Control Flow
Initialization begins with default common, ASan, LSan, and UBSan flag values, then registers all parser bindings. Overrides are applied in priority order from compile definition, `__asan_default_options()`, other sanitizer default hooks, and environment variables such as `ASAN_OPTIONS`. After parsing, `ProcessFlags` validates cross-field constraints, normalizes deprecated quarantine settings, derives default quarantine sizes, and enforces invariants like power-of-two redzones. On Windows, additional callbacks rerun parsing once user-defined weak default-option functions become visible.

## Dependencies
This file depends on the ASan flag list, activation support, sanitizer-common flag parsing, LSan and UBSan flag registries, Windows weak-symbol emulation support, and a few runtime constants like `kDefaultMallocContextSize` and `ASAN_LOW_MEMORY`.

## Integration Points
Allocator setup consumes validated redzone, quarantine, and null-return settings from here. Global-init, stack-use-after-return, string interceptor, ODR, and coverage behavior are all controlled by flags defined and processed in this unit. Activation support also depends on the same `Flags` storage for deactivated/reactivated runtimes.

## Risks
This file is where cross-sanitizer precedence and validation policy live, so subtle ordering changes can alter runtime behavior across ASan, LSan, and UBSan. Platform-specific defaults and Windows callback reprocessing are especially easy places for regressions because they only execute on certain targets.

## Test/Build Signals
The weak default `__asan_default_options` definition guarantees the symbol exists even when the user does not provide one. Build-time and runtime signals include parser registration for every entry in `asan_flags.inc`, fatal checks for invalid redzone/quarantine combinations, and Windows-specific callback wiring for late weak-function registration.
