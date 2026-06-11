# Research: sources/llvm-project/clang/test/Sema/tls_alignment.cpp

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/tls_alignment.cpp`
- Purpose: checks PS4-specific restriction that TLS variables may not exceed 32-byte alignment, including dependent/template cases.
- Important symbols/configuration: aligned/non-aligned structs, typedef-based alignment, `templated_struct`, `templated_tls`, and template `S<N>` with dependent `alignas` / `aligned` uses.
- Dependencies/integration: PS4 triple, C++17; diagnostics trigger during template instantiation as well as direct declaration.
- Risks/study notes: ABI/toolchain-policy specific; also serves as a regression test for not crashing on undeduced CTAD in TLS declarations.
