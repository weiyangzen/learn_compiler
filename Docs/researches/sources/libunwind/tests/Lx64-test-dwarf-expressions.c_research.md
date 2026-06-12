# Research: sources/libunwind/tests/Lx64-test-dwarf-expressions.c

## Purpose
This file is a local-only or variant test wrapper that reuses `Gx64-test-dwarf-expressions.c` instead of carrying its own test body.

## Important APIs/Data Structures
The wrapper itself introduces no APIs or data structures. The effective test logic, helper functions, and libunwind calls come from `Gx64-test-dwarf-expressions.c` after preprocessing.

## Control Flow
Build-time inclusion is the whole mechanism: the compiler reads `Gx64-test-dwarf-expressions.c` as part of this translation unit, so runtime control flow is exactly the reused test body with this file’s compile context and target name.

## Dependencies
Depends on `<libunwind.h>` plus `Gx64-test-dwarf-expressions.c`. Any additional helpers or assembly sources are supplied by the reused test body and `tests/Makefile.am` wiring.

## Integration Points
These wrappers let `tests/Makefile.am` build parallel generic (`G*`) and local-only (`L*`) executables against different libunwind link targets without duplicating test logic.

## Risks
Because behavior is inherited rather than restated, compile-time macros, link libraries, and target naming are the main variables. A change in the shared body can alter this wrapper even when this file stays untouched.

## Test/Build Signals
`tests/Makefile.am` names `Lx64-test-dwarf-expressions` as a check or auxiliary target. Its source body is shared with `Gx64-test-dwarf-expressions.c`, while the executable usually links against `$(LIBUNWIND_local)` for `L*` variants or a separate variant-specific link rule for non-`L*` wrappers.
