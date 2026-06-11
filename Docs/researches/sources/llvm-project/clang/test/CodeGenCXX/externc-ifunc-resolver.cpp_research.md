# Research: sources/llvm-project/clang/test/CodeGenCXX/externc-ifunc-resolver.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/externc-ifunc-resolver.cpp`

- Purpose: checks `ifunc` declarations inside `extern "C"` blocks use unmangled public names while the resolver remains an internal C++-mangled function aliased as `resolve_foo`.
- Important symbols/config: static resolver `resolve_foo`, four `ifunc` declarations with differing signatures (`foo`, `foo2`, `foo3`, `foo4`).
- Dependencies/integration: covers ELF ifunc emission, aliasing of static C++ functions into C-linkage names, and signature-specific `ifunc` types.
- Risks/study notes: useful ABI/tooling case because the resolver symbol and the ifunc symbol intentionally differ in linkage and naming.
