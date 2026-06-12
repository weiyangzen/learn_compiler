# Research: sources/gcc/libsanitizer/ubsan/ubsan_flags.cpp

## Purpose
Implements UBSan runtime flag defaults, registration, environment parsing, and interaction with shared sanitizer common flags.

## Important APIs/Data Structures
- Key APIs/symbols: `GetFlag`, `SetDefaults`, `RegisterUbsanFlags`, `InitializeFlags`.
- Key macros/constants: `UBSAN_FLAG`.

## Control Flow
Initialization first adjusts shared defaults, then populates UBSan-specific defaults from `ubsan_flags.inc`, registers both common and UBSan flags with a parser, and overlays user-provided options from `__ubsan_default_options` and `UBSAN_OPTIONS`.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"ubsan_flags.h"`, `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_flags.h"`, `"sanitizer_common/sanitizer_flag_parser.h"`, `<stdlib.h>`, `"ubsan_flags.inc"`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `SANITIZER_CAN_USE_PREINIT_ARRAY`, `UBSAN_FLAG`, `UBSAN_SYMBOLIZER_PATH`, `UBSAN_OPTIONS`, `SANITIZER_INTERFACE_WEAK_DEF`.

## Integration Points
The file ties UBSan to `sanitizer_flag_parser`, `sanitizer_flags`, and the weak default-options hook. It is called during standalone initialization and therefore controls reporting behavior across the whole runtime.

## Risks
Flag parsing bugs alter global runtime behavior in ways that look like detection bugs. The preinit-array getenv special case is also a subtle integration constraint because some initialization paths cannot safely call the normal libc `getenv` yet.

## Test/Build Signals
Signals include help output, environment-driven option parsing, and correct propagation of options like `print_stacktrace` or `silence_unsigned_overflow`. Compile-time dependency on `ubsan_flags.inc` keeps the option table centralized.
