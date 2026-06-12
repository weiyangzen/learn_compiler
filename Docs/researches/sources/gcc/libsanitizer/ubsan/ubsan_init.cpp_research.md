# Research: sources/gcc/libsanitizer/ubsan/ubsan_init.cpp

## Purpose
Centralizes UBSan runtime initialization for both standalone and plugin modes.

## Important APIs/Data Structures
- Key APIs/symbols: `GetSanititizerToolName`, `CommonInit`, `UbsanDie`, `common_flags`, `CommonStandaloneInit`, `InitAsStandalone`, `InitAsStandaloneIfNecessary`, `InitAsPlugin`.

## Control Flow
Initialization is guarded by a spin mutex and a one-time flag. Standalone mode sets the sanitizer tool name, parses flags, configures report paths and coverage, initializes suppressions, registers a die callback, and late-initializes the symbolizer; plugin mode does only the shared subset so parent tools can own the broader process setup.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_interface_internal.h"`, `"sanitizer_common/sanitizer_libc.h"`, `"sanitizer_common/sanitizer_mutex.h"`, `"sanitizer_common/sanitizer_symbolizer.h"`, `"ubsan_diag.h"`, `"ubsan_flags.h"`, `"ubsan_init.h"`. Important compile/runtime gates: `CAN_SANITIZE_UB`.

## Integration Points
This file is the nexus for flags, diagnostics, suppressions, coverage, symbolizer startup, and parent-sanitizer embedding. Many other files call `InitAsStandaloneIfNecessary` to lazily ensure this setup has happened before reporting.

## Risks
Initialization order bugs are notoriously subtle, especially when UBSan can be first sanitizer or a plugin. The distinction between standalone and plugin setup is deliberate: duplicating global process initialization in both paths would cause conflicts or duplicated output.

## Test/Build Signals
Runtime signals include correct lazy initialization, proper report paths, and sane interaction with parent sanitizers. Build-time success requires broad compatibility with sanitizer common interfaces.
