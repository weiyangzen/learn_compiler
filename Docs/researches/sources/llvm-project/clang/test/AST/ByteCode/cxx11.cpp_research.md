# Research: sources/llvm-project/clang/test/AST/ByteCode/cxx11.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/cxx11.cpp`
Large C++11 constant-evaluation conformance/regression suite comparing new and legacy interpreters. It covers template non-type arguments, recursive constant initialization (`recurse1`/`recurse2` with a FIXME), self-reference (`constexpr int b = b`, `int c = c` with `require_constant_initialization`), pointer/null dereference, banned inc/dec in `constexpr`, enum-range checking (`GH50055`), pointer NTTP final lvalue-to-rvalue diagnostics, structured cases like RVO/default member init, pseudo-dtors, volatile reads, pointer comparisons, overlapping string literal addresses, mutable/union copy-ctor reads, member-pointer calls (`GH150709`), and many extension/diagnostic edge cases. Its role is core behavioral coverage for `AST/ByteCode`; main risks are interpreter drift versus `ref`, incomplete FIXME coverage, and many target/extension-sensitive semantics.
