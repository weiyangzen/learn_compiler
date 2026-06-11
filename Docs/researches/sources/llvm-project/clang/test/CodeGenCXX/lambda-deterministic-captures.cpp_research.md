# Research: sources/llvm-project/clang/test/CodeGenCXX/lambda-deterministic-captures.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/lambda-deterministic-captures.cpp`
- Purpose: ensures deterministic capture layout/order for lambda captures of constexpr floats and references.
- Important symbols/config: `stream`, `foo()`, captures `s`, `f_zero`, `f_one`, `f_two`.
- Dependencies/integration: x86_64 Linux; checks field initialization order in lambda object and corresponding access order in lambda body.
- Risks/study notes: small but useful for stable codegen/debugging; protects against non-deterministic reverse-iteration bugs.
