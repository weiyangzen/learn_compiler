# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-likelihood-if-vs-builtin-expect.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-likelihood-if-vs-builtin-expect.cpp`
- Purpose: compares `[[likely]]`/`[[unlikely]]` with `__builtin_expect` after `opt -passes=lower-expect`, ensuring both yield identical `branch_weights`.
- Important symbols/config: paired functions (`ab1`/`al`, `ab0`/`au`, etc.) cover `&&`, `||`, `!`, ternary expressions, and forms with/without init-statements. Expected metadata is `2000:1` for likely and `1:2000` for unlikely.
- Dependencies/integration: spans Clang codegen plus LLVM’s `lower-expect` pass.
- Risks: this is sensitive to changes in LLVM’s canonical probabilities or how short-circuit expressions are broken into branches. Useful for studying semantic equivalence rather than raw IR shape at the Clang boundary.
