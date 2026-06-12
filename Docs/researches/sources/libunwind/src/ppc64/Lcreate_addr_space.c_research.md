# Research: sources/libunwind/src/ppc64/Lcreate_addr_space.c

## Purpose
Thin local-only wrapper that compiles the shared PPC64 implementation from `Gcreate_addr_space.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_create_addr_space()` from `Gcreate_addr_space.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` preprocessor gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gcreate_addr_space.c` when `!UNW_REMOTE_ONLY`. In local-only mode the shared body returns `NULL` instead of allocating a remote address space.

## Dependencies
Directly depends on `<libunwind.h>` and `Gcreate_addr_space.c`; runtime dependencies come from the included body.

## Integration Points
Integrates shared PPC64 logic into the local-only library so one implementation body serves both generic and local builds.

## Risks
Main risk is macro/build drift between the wrapper and `Gcreate_addr_space.c`. Functional regressions usually originate in the included source, not here.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_create_addr_space()` in local-only mode.
