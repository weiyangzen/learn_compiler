# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/asm/ppc_asm.h

## Purpose
Adapts kernel PowerPC assembly macros for userspace copyloop selftests.

## Important APIs/Data Structures
Includes `<ppc-asm.h>`, defines register aliases, stack frame offsets, `_GLOBAL` remapping to `test_*` symbols, export/no-op feature-section macros, exception-table emission via `EX_TABLE`, and stream prefetch setup macros.

## Control Flow
No runtime flow; the assembler expands these macros while building copied kernel assembly into test-callable functions.

## Dependencies
Depends on the system/kernel `ppc-asm.h` include and the copyloops Makefile defining `SELFTEST` and include paths.

## Integration Points
Central integration layer between kernel-style `.S` files and the userspace validators that call `test_*` symbols.

## Risks
Macro mismatches can silently change function names, exception table layout, or feature-conditional code assembled into tests.

## Test/Build Signals
Successful assembly of all copyloop variants is the main build signal; runtime failures may trace back to incorrect macro adaptation.
