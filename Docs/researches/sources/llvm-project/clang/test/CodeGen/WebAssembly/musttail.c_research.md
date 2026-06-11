# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/musttail.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/musttail.c`
- Purpose/config: Verifies target-dependent handling of `[[clang::musttail]]` for WebAssembly by compiling once with `+tail-call` and once without, using `-verify` prefixes `tail` and `notail`. It also probes `__has_attribute(musttail)` via `#warning`.
- Integration/risks/study notes: Main symbols are trivial `foo`/`bar`; the actual check is diagnostic behavior, not IR. Study note: this file is about attribute availability/reporting on the target, and the expected `unknown attribute 'clang::musttail' ignored` path shows the frontend gate is target-sensitive.
