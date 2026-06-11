# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-abi-tag.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-abi-tag.cpp`
- Purpose: broad test of `abi_tag` propagation through variables, functions, templates, inline namespaces, local statics, operators, conversions, and NTTP references.
- Important symbols/config: many tagged types/functions `A`..`A18`, namespaces `N19`, `pr30440`; local static inside `f13`; tags from inline namespaces `Names1/Names2`.
- Dependencies/integration: multiple Linux triples and Itanium ABI; checks mangled names only.
- Risks/study notes: dense ABI-tag reference file; very useful for understanding where tags accumulate, are suppressed, or propagate through templates and locals.
