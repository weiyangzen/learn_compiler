# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/hide_from_abi.cpp

## Purpose
Implements a clang-tidy check enforcing correct _LIBCPP_HIDE_FROM_ABI usage on libc++ function definitions.

## Important APIs/Data Structures
libcpp::hide_from_abi constructor, registerMatchers, check, local AST matchers hasFullSpecializations and isTrivial.

## Control Flow
Matchers find free function definitions missing visibility/abi_tag attributes, member function definitions missing attributes, and defaulted special members in trivial classes that should not be marked. check emits diagnostics, skipping member checks in pre-C++11.

## Dependencies
Depends on clang-tidy APIs, AST matchers, and hide_from_abi.hpp.

## Integration Points
Registered as libcpp-hide-from-abi and used by libc++ lint tests over headers/sources.

## Risks
Many exemptions encode ABI policy and current instantiation limitations; changing them can create noisy diagnostics or miss ABI visibility regressions.

## Test/Build Signals
Build signal is plugin compilation; runtime test signal is expected clang-tidy diagnostics.
