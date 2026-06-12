# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CopyConstructorMutatesArgumentCheck.cpp

Purpose
- Implements `bugprone-copy-constructor-mutates-argument`, warning when copy constructors or copy assignment operators mutate the source object.

Important APIs/data structures
- Uses bindings `ChangedPVD`, `MutatingOp`, and `MutatingCall`; builds matchers for assignments to the source parameter/member chain and calls to member functions that mutate `this`.

Control flow
- `registerMatchers()` attaches `MutatesSource` to copy constructors and copy assignment operators; `check()` diagnoses either mutating calls or assignments.

Dependencies
- Depends on ASTMatchers and CXX method/constructor semantics.

Integration points
- Registered as `bugprone-copy-constructor-mutates-argument`; C++-only in header.

Risks
- The member-function mutation model is body-based and may miss external/library mutations or over-report through shallow self-assignment patterns; lvalue-reference first-parameter matching is central.

Test/build signals
- Tests should cover direct assignment to source, member assignment, mutating member calls, const/non-const source refs, copy assignment, and benign reads.
