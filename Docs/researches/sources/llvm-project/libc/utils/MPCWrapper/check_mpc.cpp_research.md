# Research: sources/llvm-project/libc/utils/MPCWrapper/check_mpc.cpp

## Purpose
- Provides a minimal compile/link probe for the external MPC library.

## Important APIs/Data Structures
- Includes `<mpc.h>` and exercises `mpc_init2`/`mpc_clear` on one `mpc_t`.

## Control Flow
- `main` initializes and clears an MPC value, returning zero if the library is usable.

## Dependencies
- Includes: `<mpc.h>`
- Depends on local libc support headers and external numerical libraries where included.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- This only validates basic header/link availability, not numerical correctness.

## Test/Build Signals
- Source length: 8 lines.
