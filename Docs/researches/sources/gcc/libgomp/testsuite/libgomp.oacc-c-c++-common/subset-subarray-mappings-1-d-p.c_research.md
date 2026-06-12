# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/subset-subarray-mappings-1-d-p.c

## Purpose
Configures the common subset-subarray mapping regression to run with directive-based mapping constructs and pointer-backed storage.

## Important APIs/Data Structures
This file contains only a guarded include of `subset-subarray-mappings-1-r-p.c` plus test directives defining `OPENACC_DIRECTIVES` and `POINTERS`. The included body contributes the real APIs and buffers.

## Control Flow
The compiler preprocesses the common body with `POINTERS` enabled, so helper functions allocate buffers with `malloc` and use directive-managed `enter/exit data` regions. Runtime control then follows the included `main` path.

## Dependencies
Depends on the included common test implementation, the OpenACC directives front end, and the testsuite skip for `ACC_MEM_SHARED=1`.

## Integration Points
Pairs with the array variant and the runtime-API variants to ensure the same semantic checks cover both host representation styles and mapping interfaces.

## Risks
Pointer-based mappings are usually more sensitive to offset arithmetic and aliasing assumptions than fixed arrays, so this specialization is where incorrect device-pointer rebasing is most likely to surface.

## Test/Build Signals
The wrapper has no run-time logic of its own. The relevant signals are the `dg-additional-options` settings and whether the included assertions pass for the pointer/directive path.
