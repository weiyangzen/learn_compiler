# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/enter_exit-lib.c

## Purpose
This file checks interoperability between pragma-based enter/exit data regions and the OpenACC runtime library functions `acc_copyin` and `acc_copyout`.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc enter data copyin (p[0:1])`, `#pragma acc parallel present (p[0:1]) num_gangs (1)`, `#pragma acc exit data copyout (p[0:1])`. Runtime/library entry points referenced directly include `acc_copyout`, `acc_copyin`. Direct includes in this file are `#include <stdlib.h>`, `#include <assert.h>`, `#include <openacc.h>`.

## Control Flow
The program runs four small scenarios that cover all combinations of pragma input/output and library input/output around a `parallel present` kernel that writes one integer.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<assert.h>`, `<openacc.h>`. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The integration risk is mismatched bookkeeping between the directive path and the runtime API path. If they do not share the same mapping table, one side will fail to find or copy back the object created by the other.

## Test/Build Signals
Each scenario ends with an `assert` on `p[0]`, so runtime success means all four interoperability directions produced the expected copied-back value. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
