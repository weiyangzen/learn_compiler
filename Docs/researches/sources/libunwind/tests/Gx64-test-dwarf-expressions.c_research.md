# Research: sources/libunwind/tests/Gx64-test-dwarf-expressions.c

## Purpose
Validates x86_64 DWARF expression support by recovering a clobbered register from an outer frame.

## Important APIs/Data Structures
`DW_CFA_expression_testcase()` from assembly, `recover_register()`, `unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_get_reg()`.

## Control Flow
The assembly helper arranges a stack frame that uses `DW_CFA_expression` rules. `recover_register()` walks up a caller-selected number of frames and reads the requested register value, and `main()` checks that `r12` is clobbered at one depth but correctly restored at the next.

## Dependencies
Depends on `x64-test-dwarf-expressions.S`, which is referenced by `tests/Makefile.am`.

## Integration Points
Built as `Gx64-test-dwarf-expressions` in the x86_64 arch test set and linked against both generic and local libunwind; `Lx64-test-dwarf-expressions.c` is the local-only wrapper.

## Risks
The test depends on an exact hand-written assembly scenario and on the backend’s register numbering matching the DWARF expression rules used there.

## Test/Build Signals
Direct x86_64 arch check target in `Makefile.am`.
