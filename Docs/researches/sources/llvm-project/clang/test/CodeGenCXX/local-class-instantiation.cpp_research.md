# Research: sources/llvm-project/clang/test/CodeGenCXX/local-class-instantiation.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/local-class-instantiation.cpp`
- Purpose: ensures local classes inside generic lambdas can reference lambda parameters during constructor/destructor/operator codegen.
- Important symbols/config: `LambdaContainingLocalClasses::GH59734`, local `Guard`, variable template `GH132208`, local `OnScopeExit`, `bar()`.
- Dependencies/integration: C++17 Itanium ABI; checks emitted methods for those local classes.
- Risks/study notes: regression for DeclRefExpr creation and mangling of local classes inside templated/lambda contexts.
