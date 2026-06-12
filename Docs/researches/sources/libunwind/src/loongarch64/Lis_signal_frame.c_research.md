# Research: sources/libunwind/src/loongarch64/Lis_signal_frame.c

## Purpose
- This file exists to compile the local-only signal-frame detector by including the generic implementation.
- It is intentionally tiny: the actual runtime logic lives in `Gis_signal_frame.c`, while this wrapper selects the local-only build configuration.

## Important APIs/Data Structures
- Key mechanism: `#define UNW_LOCAL_ONLY` plus inclusion of `Gis_signal_frame.c` to reuse the generic implementation without duplicating code.
- Direct includes: `<libunwind.h>`, `"Gis_signal_frame.c"`.

## Control Flow
- Preprocessor flow defines `UNW_LOCAL_ONLY`, includes `<libunwind.h>`, and then textually includes `Gis_signal_frame.c` when `UNW_REMOTE_ONLY` is not set.
- There is no file-local runtime algorithm; behavior is inherited entirely from the included generic implementation after compile-time mode selection.

## Dependencies
- Compile-time dependencies come from `<libunwind.h>`, `"Gis_signal_frame.c"`.
- The wrapper depends completely on `Gis_signal_frame.c` for executable logic.

## Integration Points
- Integration is compile-time: consumers link the symbols produced from `Gis_signal_frame.c` but with local-only configuration forced by this wrapper.

## Risks
- Because the file is only a wrapper, any behavioral fix has to land in the included `G*` implementation rather than here.

## Test/Build Signals
- Build signal: this file only compiles if the matching `G*` implementation is valid under `UNW_LOCAL_ONLY` and `!UNW_REMOTE_ONLY`.
- Compile-time behavior changes under `UNW_REMOTE_ONLY`/`UNW_LOCAL_ONLY`, so both mode combinations matter when validating this path.

