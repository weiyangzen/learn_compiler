# Research: sources/llvm-project/libcxx/test/libcxx/assertions/semantics/assertion_semantic_incorrect_value.sh.cpp

## Purpose
This shell/verify test checks that invalid `_LIBCPP_ASSERTION_SEMANTIC` macro values are rejected with readable compile-time errors.

## Important APIs/Data Structures
The file includes `<cassert>` and uses lit `RUN` lines to compile with `_LIBCPP_ASSERTION_SEMANTIC` set to `42`, `_LIBCPP_ASSERTION_SEMANTIC_HARDENING_DEPENDENT`, `0`, `1`, or defined without a value. The expected error lists valid semantic constants: ignore, observe, quick enforce, and enforce.

## Control Flow
Each `RUN` line invokes `%{verify}` with a different invalid macro setting. The verifier checks that the configuration header emits the annotated error.

## Dependencies
Lit excludes C++03 and configurations without experimental observe semantic support, requires verify support, and disables modules.

## Integration Points
It validates libc++ assertion semantic configuration and prevents unsupported macro values from silently changing hardening behavior.

## Risks
Accepting boolean-style or internal sentinel values would make assertion semantics ambiguous. Error text changes require verify updates.

## Test/Build Signals
Passing means every invalid assertion semantic value is rejected at compile time.
