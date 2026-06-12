# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/asan-deque.cpp

## Purpose
Tests LLDB inspection of `std::deque` contents in an AddressSanitizer build.

## Important APIs/Data Structures
Defines `A`, `deq_t`, an explicit `std::deque<A>` instantiation, and an `escape` function to keep the deque live.

## Control Flow
The program pushes two values, stops before and during pop-front iteration, and Dexter watches indexed deque elements.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
ASan plus debugger interaction is known flaky here, and the test is explicitly XFAIL for LLDB.

## Test/Build Signals
RUN builds with `-fsanitize=address -glldb`; test is XFAIL for LLDB and gated away from ASanified test hosts.
