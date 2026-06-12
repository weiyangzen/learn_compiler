# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CapturingThisInMemberVariableCheck.cpp

Purpose
- Implements detection of lambdas or bind calls capturing `this` and storing the callable in configured member wrapper types.

Important APIs/data structures
- Options: `FunctionWrapperTypes` and `BindFunctions`; custom `correctHandleCaptureThisLambda` matcher; matchers for `fieldDecl`, lambda captures, bind calls, ctor initializers, and in-class initializers.

Control flow
- Constructor parses semicolon-separated options, `storeOptions()` serializes them, `registerMatchers()` finds unsafe member initialization in records without correct copy/move handling, and `check()` emits a warning plus a note on the field.

Dependencies
- Depends on tidy matcher/options utilities, `DeclCXX`, AST matchers, and regex name matching helpers.

Integration points
- Registered as `bugprone-capturing-this-in-member-variable`; requires C++11 and ignores implicit AST nodes via traversal override in the header.

Risks
- The “correct handling” matcher is heuristic and may miss custom safe ownership designs; configured regex names can over/under-match; copy/move-defaulting rules are subtle.

Test/build signals
- Tests should cover lambda `[this]`, init-capture `[self=this]`, `std::bind`, configured wrappers/bind functions, deleted/defaulted copy/move operations, field initializers, ctor initializers, and option serialization.
