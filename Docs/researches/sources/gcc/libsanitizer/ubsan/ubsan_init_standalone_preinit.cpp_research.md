# Research: sources/gcc/libsanitizer/ubsan/ubsan_init_standalone_preinit.cpp

## Purpose
Installs a `.preinit_array` startup hook for standalone UBSan on platforms that support preinit execution.

## Important APIs/Data Structures
- Key APIs/symbols: `PreInitAsStandalone`.
- Build/feature gates: `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Control Flow
When `SANITIZER_CAN_USE_PREINIT_ARRAY` is enabled, a function pointer in `.preinit_array` calls `InitAsStandalone` and `InitializeDeadlySignals` before ordinary constructors run.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"sanitizer_common/sanitizer_internal_defs.h"`, `"ubsan_init.h"`, `"ubsan_signals_standalone.h"`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Integration Points
This is an alternative bootstrap path to `ubsan_init_standalone.cpp`, chosen for platforms where earliest-possible initialization is desirable or required.

## Risks
Preinit code runs under tighter restrictions than normal constructors, which is why other parts of the runtime are careful about early `getenv` usage and lazy initialization. Mistakes here can fail before normal process startup is even stable.

## Test/Build Signals
The main signal is correct section placement and startup behavior on preinit-capable targets.
