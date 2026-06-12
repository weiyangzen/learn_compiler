# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ComparePointerToMemberVirtualFunctionCheck.cpp

Purpose
- Implements detection of equality/inequality comparisons involving pointers to member virtual functions except comparisons with null member pointer constants.

Important APIs/data structures
- Defines local `isVirtual` matcher and diagnostic text; matches direct `&VirtualMethod` and indirect member-pointer variables in `==`/`!=` binary operators.

Control flow
- Matcher binds `binary_operator` and optional `indirect_member_pointer`; `check()` diagnoses direct virtual method pointers immediately, or searches the member-pointer class/base methods for same-signature virtual candidates before warning with notes.

Dependencies
- Depends on AST type APIs, CXX declarations, cast kinds, ASTMatchers, diagnostics, and `SmallVector`.

Integration points
- Registered as `bugprone-compare-pointer-to-member-virtual-function`; header limits it to C++.

Risks
- Indirect detection is conservative and signature-based; base traversal and canonical member pointer types must be correct for multiple inheritance/template cases.

Test/build signals
- Tests should cover direct virtual member comparisons, null comparisons, non-virtual member pointers, indirect variables, base-class virtual candidates, and C++ gating.
