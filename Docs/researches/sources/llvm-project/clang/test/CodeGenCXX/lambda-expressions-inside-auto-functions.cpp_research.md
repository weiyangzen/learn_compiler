# Research: sources/llvm-project/clang/test/CodeGenCXX/lambda-expressions-inside-auto-functions.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/lambda-expressions-inside-auto-functions.cpp`
- Purpose: tests mangling/linkage of lambdas nested inside `auto`-returning functions, inline members, variable templates, and ABI-compat mode differences.
- Important symbols/config: namespaces `non_inline_function`, `inline_member_function`, `inline_function`; generic `foo2`, templated `A::default_lambda`, `func`.
- Dependencies/integration: Darwin x86_64 with latest ABI and `-fclang-abi-compat=6.0`; checks emitted lambda call operators and mangled names.
- Risks/study notes: naming/linkage regression test across ABI-compat modes; good reference for lambda mangling inside deduced-return contexts.
