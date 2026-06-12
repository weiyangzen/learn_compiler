# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CapturingThisInMemberVariableCheck.h

Purpose
- Declares the check for storing callables that capture `this` in class member variables without safe copy/move handling.

Important APIs/data structures
- Class stores parsed `FunctionWrapperTypes` and `BindFunctions`, overrides matcher/check/options methods, language support, and traversal kind.

Control flow
- Constructor is non-trivial because options are parsed in the implementation; all analysis is in the `.cpp`.

Dependencies
- Depends on `ClangTidyCheck.h`, AST type traits, and `<optional>` for traversal return type.

Integration points
- Included by the bugprone module and paired with implementation.

Risks
- Private vectors are `StringRef` lists derived from option storage, so lifetime relies on clang-tidy option string storage patterns.

Test/build signals
- Build and option-roundtrip tests validate this declaration.
