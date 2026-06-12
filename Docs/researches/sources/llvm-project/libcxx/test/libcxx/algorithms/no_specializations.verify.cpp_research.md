# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/no_specializations.verify.cpp

## Purpose
This PSTL verify test checks that user specializations of execution-policy detection traits are diagnosed, matching the standard rule that users must not specialize those traits.

## Important APIs/Data Structures
The file includes `<execution>`, defines a dummy `S`, then attempts to specialize `std::is_execution_policy<S>` and `std::is_execution_policy_v<S>`. Both declarations carry expected-error annotations.

## Control Flow
There is no runtime flow. The test succeeds only if compilation rejects the attempted specializations.

## Dependencies
Lit excludes C++03, C++11, C++14, and configurations with incomplete PSTL disabled. It expects no diagnostics beyond the annotated errors.

## Integration Points
It protects libc++'s execution-policy trait machinery and conformance to `[execpol.type]` constraints.

## Risks
If implementation traits are renamed or guarded differently, user specializations might slip through. Diagnostic wording is also part of the verify contract.

## Test/Build Signals
Passing means both class-template and variable-template specialization attempts are rejected with the expected messages.
