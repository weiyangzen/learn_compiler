# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ppc64.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ppc64.h`
- Purpose: shared PPC64 relocation, TOC, and PLT/stub support with endian-aware inline fixups. Important symbols are `EdgeKind_ppc64`, `PLTCallStubKind`, stub-content tables, `TOCTableManager`, `PLTTableManager`, endian helpers for prefixed instructions, `relocateHalf16`, and templated `applyFixup`.
- Dependencies / integration: combines generic graph APIs with PPC64-specific TOC-relative addressing, branch/call stub synthesis, and big/little-endian instruction encoding; request edges are rewritten into concrete TOC/GOT/call edges. Risks and study notes: TOC semantics are central, external-call rewriting is stateful (`StubKind`), prefixed-instruction handling is subtle, and many relocations assume specific instruction adjacency / padding (e.g. restore-TOC path expects a `nop`).
