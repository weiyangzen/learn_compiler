# Research: sources/libunwind/src/ia64/Lreg_states_iterate.c

## Purpose
- This file is a local-only shim that instantiates `sources/libunwind/src/ia64/Greg_states_iterate.c` for builds that define `UNW_LOCAL_ONLY`.
- It avoids maintaining a second copy of the IA-64 implementation by reusing the generic source file and letting preprocessor conditionals remove remote-specific paths.

## Important APIs/Data Structures
- The wrapper's only local logic is `#define UNW_LOCAL_ONLY`; it then reuses the paired implementation via `#include "Greg_states_iterate.c"`.
- The file also includes `<libunwind.h>` so the paired implementation is instantiated with the public local-only configuration and the correct symbol namespace.
- The externally visible APIs are the same as in `Greg_states_iterate.c`, but they are compiled for the local-only libunwind build where remote-address-space branches are compiled out.

## Control Flow
- There is no standalone runtime control flow in this wrapper. The translation unit defines the local-only mode and immediately includes the paired `G*` implementation.
- All effective branching, exported functions, and data-structure behavior therefore come from the included file after its `#ifdef UNW_LOCAL_ONLY` sections are resolved by the compiler or assembler.

## Dependencies
- The wrapper depends directly on `sources/libunwind/src/ia64/Greg_states_iterate.c` and inherits that file's requirements, helper macros, and internal data structures.
- It also depends on the build system selecting the local-only library configuration so that symbol naming and feature selection match the intended `_UL...` implementation set.

## Integration Points
- These `L*` wrappers are how libunwind produces the local-only IA-64 objects without forking the real implementation source.
- Downstream integration happens at link time: local-only archives or shared objects pull in this translation unit instead of a remote-capable `G*` variant.

## Risks
- The wrapper is tiny, but it is tightly coupled to preprocessor structure inside the paired source. A future include-order or macro-contract change can silently change the generated local-only behavior.
- Because behavior is inherited rather than duplicated, debugging local-only regressions requires reading the included `G*` file and understanding which branches were compiled away.

## Test/Build Signals
- The strongest build signal is that the file is only a handful of lines and should compile or assemble cleanly when `UNW_LOCAL_ONLY` is valid for the paired implementation.
- There are no file-local tests here; verification comes from the same unwind, resume, and initialization paths exercised through the generated local-only library.
