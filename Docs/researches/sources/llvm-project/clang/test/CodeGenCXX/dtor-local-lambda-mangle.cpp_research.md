# Research: sources/llvm-project/clang/test/CodeGenCXX/dtor-local-lambda-mangle.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dtor-local-lambda-mangle.cpp`

- Purpose: verifies lambda types inside local structs in constructors and destructors get distinct, stable manglings.
- Important symbols/config: `E::E()`, templated `E::E(T)`, and `E::~E()` each create a local struct containing a lambda-initialized member; checks target `_ZTS...` typeinfo names.
- Dependencies/integration: covers Itanium mangling for lambdas in constructor/destructor contexts, including template constructors.
- Risks/study notes: the test is about type naming, not runtime behavior. The destructor case is important because constructor/destructor naming contexts are distinct and historically easy to collide.
