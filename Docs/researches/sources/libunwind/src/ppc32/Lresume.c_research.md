# Research: sources/libunwind/src/ppc32/Lresume.c

## Purpose
Thin local-only wrapper for the shared PPC32 implementation in `Gresume.c`. It exists to emit the local build variant, not to add runtime logic.

## Important APIs/Data Structures
No file-local functions or structs beyond the preprocessor include pattern. The effective API is `unw_resume()` inherited from `Gresume.c`, plus the `UNW_LOCAL_ONLY` macro gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and textually include `Gresume.c` when `!UNW_REMOTE_ONLY`. All machine-state restore semantics come from the included body.

## Dependencies
Directly depends on `<libunwind.h>` and `Gresume.c`; runtime dependencies come entirely from the included body.

## Integration Points
Integrates the shared implementation into the local-only libunwind build so PPC symbols are emitted under the expected visibility and naming rules.

## Risks
Main risk is drift between wrapper assumptions and the included body’s macro expectations. Review surface here is tiny, so real regressions usually live in `Gresume.c`.

## Test/Build Signals
Build signal is structural: the file is only a small include wrapper. Validation comes from successfully building and exercising `unw_resume()` in local-only configurations.
