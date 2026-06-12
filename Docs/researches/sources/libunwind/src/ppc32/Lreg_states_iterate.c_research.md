# Research: sources/libunwind/src/ppc32/Lreg_states_iterate.c

## Purpose
Thin local-only wrapper for the shared PPC32 implementation in `Greg_states_iterate.c`. It exists to emit the local build variant, not to add runtime logic.

## Important APIs/Data Structures
No file-local functions or structs beyond the preprocessor include pattern. The effective API is `unw_reg_states_iterate()` inherited from `Greg_states_iterate.c`, plus the `UNW_LOCAL_ONLY` macro gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and textually include `Greg_states_iterate.c` when `!UNW_REMOTE_ONLY`. The listed subset does not include the shared body, so the wrapper itself is the only visible logic here.

## Dependencies
Directly depends on `<libunwind.h>` and `Greg_states_iterate.c`; runtime dependencies come entirely from the included body.

## Integration Points
Integrates the shared implementation into the local-only libunwind build so PPC symbols are emitted under the expected visibility and naming rules.

## Risks
Main risk is drift between wrapper assumptions and the included body’s macro expectations. Review surface here is tiny, so real regressions usually live in `Greg_states_iterate.c`.

## Test/Build Signals
Build signal is structural: the file is only a small include wrapper. Validation comes from successfully building and exercising `unw_reg_states_iterate()` in local-only configurations.
