# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CopyConstructorInitCheck.cpp

Purpose
- Implements `bugprone-copy-constructor-init`, warning when copy constructors default-construct copyable bases instead of copy-constructing them.

Important APIs/data structures
- Matcher finds copy constructors with base initializers whose initializer calls a default constructor, excluding instantiated templates.

Control flow
- `check()` scans constructor initializers, filters empty/non-copyable bases and aliases/macro cases, emits one warning per constructor, and builds fix-its to insert missing base copy initializers or constructor arguments when safe.

Dependencies
- Depends on ASTContext, ASTMatchers, Lexer, CXX constructor/base APIs, and FixIt hints.

Integration points
- Registered as `bugprone-copy-constructor-init`; C++-only in header.

Risks
- Fix-it generation is sensitive to initializer ordering, aliases, macro locations, unnamed parameters, and deleted/private copy constructors.

Test/build signals
- Tests should cover implicit and written base initializers, multiple bases, typedef/template aliases, macro locations, missing parameter names, reorder-safe fix-its, and non-copyable bases.
