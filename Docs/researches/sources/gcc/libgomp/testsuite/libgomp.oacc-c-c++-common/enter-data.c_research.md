# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/enter-data.c

## Purpose
This regression test verifies that `pcopyin` and `pcreate` on `enter data` do not trip duplicate-mapping failures when the object is already present.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc enter data copyin (a)`, `#pragma acc enter data pcopyin (a)`, `#pragma acc enter data pcreate (a)`, `#pragma acc exit data delete (a)`, `#pragma acc enter data create (a)`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
The control flow is intentionally tiny: it enters data for the same scalar `a` under several present-aware clauses, deletes it, then repeats with a different first clause ordering.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations.

## Risks
The risk is an overly strict runtime that treats present-aware enter-data clauses as conflicting remaps instead of reference-count or no-op operations.

## Test/Build Signals
A passing run is simply successful completion without a runtime duplicate-mapping error. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
