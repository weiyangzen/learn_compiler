# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CrtpConstructorAccessibilityCheck.cpp

Purpose
- Implements `bugprone-crtp-constructor-accessibility`, warning when a CRTP base can be constructed/inherited as a regular template class or cannot be constructed by the derived class due to friendship.

Important APIs/data structures
- Helpers detect private constructors, friend declarations for the derived template parameter/class, derived template argument index, and fix-its to wrap constructors in `private:` then restore original access.

Control flow
- Matcher finds class template specializations whose template arguments include a class derived from the specialization; `check()` inspects the primary template definition, suggests friendship, creates an implicit private default constructor when needed, and diagnoses public/protected constructors.

Dependencies
- Depends on lexer utility helpers, ASTMatchers, CXX template/friend/constructor APIs, and FixIt hints.

Integration points
- Registered as `bugprone-crtp-constructor-accessibility`; supports C++11+.

Risks
- Fix-its manipulate access labels using source offsets and can be fragile with macros/comments/unusual formatting; friend insertion assumes a named template parameter.

Test/build signals
- Tests should cover public/protected/private/deleted constructors, implicit constructors, struct/class defaults, friend parameter/class forms, templates with multiple parameters, and fix-it output.
