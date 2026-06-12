# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signal-handler.cpp

## Purpose
This C++11/C++14 test validates `bugprone-signal-handler` rules that are specific to pre-C++17 signal handlers: C linkage requirements, lambda rejection, and bans on C++-only constructs inside handlers.

## Important APIs and Data Structures
Important APIs and data structures are `std::signal`, non-standard `signal` overloads, `callback_t`, `handler_unsafe`, `handler_cpp`, `handler_cpp_indirect`, fixture headers `stdcpp.h` and `stdio.h`, and C++ constructs such as constructors, member calls, lambdas, try/catch, casts, `new`/`delete`, `nullptr`, bool literals, default arguments, and range-for.

## Control Flow
The invalid-handler section warns on handlers without C linkage and lambdas registered with `std::signal`, while ignoring non-standard signal functions. The C++ construct section registers an `extern "C"` handler and expects warnings plus remarks naming the internal AST node kind for each disallowed construct. The indirect section checks note chains through a C-linkage callee and warns when a non-C-linkage function is called from a handler.

## Dependencies
It depends on C++11/C++14 mode, fixture headers under `Inputs/signal-handler`, target selection, C linkage detection, and AST-node classification.

## Integration Points
It integrates signal-handler analysis with C++ language restrictions that the file notes are not yet handled for C++17-or-later mode.

## Risks
Risks include treating non-standard `signal` overloads as registrations, missing indirect C++-only constructs, or losing the diagnostic remarks that identify the parsed AST node.

## Test/Build Signals
Signals are warnings and notes for registered unsafe/pre-C++17-invalid handlers, no diagnostics for non-standard `signal` calls, and remarks such as `CXXConstructExpr`, `CXXMemberCallExpr`, `CXXTryStmt`, and `CXXNewExpr`.
