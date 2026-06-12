# Research: sources/gcc/libsanitizer/ubsan/ubsan_init_standalone.cpp

## Purpose
Provides static-constructor style startup for standalone UBSan builds that cannot or do not use a preinit array.

## Important APIs/Data Structures
- Key types: `UbsanStandaloneInitializer`.
- Key APIs/symbols: `EarlySanitizerInit`, `UbsanStandaloneInitializer`.
- Build/feature gates: `SANITIZER_FUCHSIA`.

## Control Flow
A process-global initializer object calls `InitAsStandalone` and then installs deadly-signal support during static initialization. Fuchsia additionally exposes an empty `EarlySanitizerInit` hook because no extra startup work is needed there.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"sanitizer_common/sanitizer_internal_defs.h"`, `"ubsan_init.h"`, `"ubsan_signals_standalone.h"`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `SANITIZER_FUCHSIA`.

## Integration Points
This file is part of the standalone runtime bootstrap path and works with `ubsan_signals_standalone.cpp` and the main initialization unit.

## Risks
Static initialization order is always a risk in sanitizer runtimes. The file is intentionally thin so that most policy stays in `ubsan_init.cpp`, reducing duplicated startup logic.

## Test/Build Signals
The signal is successful early runtime setup in standalone builds on targets that rely on constructors rather than `.preinit_array` startup.
