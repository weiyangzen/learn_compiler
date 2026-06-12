# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/data-clauses.h

## Purpose
This header supplies the full executable test body for the `data-clauses-*` wrappers by parameterizing the OpenACC construct through the `CONSTRUCT` macro.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc CONSTRUCT /* copyout */ present_or_copyout (v) copyin (i, j)`, `#pragma acc CONSTRUCT /* copyout */ present_or_copyout (v) copyout (i, j)`, `#pragma acc CONSTRUCT /* copyout */ present_or_copyout (v) copy (i, j)`, `#pragma acc CONSTRUCT /* copyout */ present_or_copyout (v) create (i, j)`, `#pragma acc CONSTRUCT /* copyout */ present_or_copyout (v) present_or_copyin (i, j)`, `#pragma acc CONSTRUCT /* copyout */ present_or_copyout (v) present_or_copyout (i, j)`, and 6 more. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract.

## Control Flow
The `main` routine runs a long clause matrix against global `i` and local `j`/`v`, checking how `copyin`, `copyout`, `copy`, `create`, and the `present_or_*` family behave under the chosen construct. The wrappers decide whether this body is instantiated under `parallel` or `kernels` and whether LTO/IPA-PTA is enabled.

## Dependencies
This file has no normal `#include` dependencies beyond implicit compiler builtins.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations.

## Risks
The most important risk is semantic drift between clause kinds when they are routed through different construct implementations. Because the same body is reused, any difference between `parallel` and `kernels` should surface as a changed post-region value pattern rather than as a separate source-level discrepancy.

## Test/Build Signals
A good build signal is that the wrappers compile this header cleanly in all four modes. Runtime success is every `__builtin_abort()` check remaining inactive. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
