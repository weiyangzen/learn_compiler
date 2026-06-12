# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/abi_tag_on_virtual.cpp

## Purpose
Implements a clang-tidy check forbidding ABI tag attributes on virtual functions.

## Important APIs/Data Structures
libcpp::abi_tag_on_virtual constructor, registerMatchers, check.

## Control Flow
registerMatchers binds virtual CXXMethodDecl nodes with clang::attr::AbiTag. check emits a diagnostic recommending _LIBCPP_HIDE_FROM_ABI_VIRTUAL instead of _LIBCPP_HIDE_FROM_ABI.

## Dependencies
Depends on clang-tidy check APIs, AST matchers, and abi_tag_on_virtual.hpp.

## Integration Points
Registered by libcpp_module.cpp as libcpp-avoid-abi-tag-on-virtual and run by libc++ lint tests.

## Risks
False positives/negatives affect arm64e pointer-authentication ABI safety. The matcher assumes AbiTag accurately represents the macro expansion consequence.

## Test/Build Signals
Build signal is plugin compilation; test signal is clang-tidy diagnostics on fixture headers.
