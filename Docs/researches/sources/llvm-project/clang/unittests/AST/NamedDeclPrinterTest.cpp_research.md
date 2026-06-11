# Research: sources/llvm-project/clang/unittests/AST/NamedDeclPrinterTest.cpp

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/NamedDeclPrinterTest.cpp`
- Purpose: regression suite for `NamedDecl::printQualifiedName()` and `printNestedNameSpecifier()`.
- Important symbols: `PrintedNamedDeclMatches()` toggles `PrintingPolicy.SuppressUnwrittenScope`; helpers target C++98, C++11, ObjC properties, and nested-name-specifier printing; `PrintMatch` exists but is not used by the visible tests.
- Dependencies/config: `ASTPrint.h`, `PrettyPrinter`, AST matchers, `tooling`, and ObjC++ parsing flags including non-fragile ABI forcing for ivar tests.
- Integration/risk/study notes: exercises anonymous namespaces, inline namespaces, scoped/unscoped enums, ObjC class extensions, and lambda/anonymous-tag nested scopes; output is highly policy-dependent, especially around “written” vs synthesized scopes.
