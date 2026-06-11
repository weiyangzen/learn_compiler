# Research: sources/llvm-project/clang/test/CodeGenCXX/inheriting-constructor.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inheriting-constructor.cpp`
- Purpose: extensive inheriting-constructor ABI/codegen suite for Itanium and MS ABI, including virtual bases, inline vs non-inline paths, inalloca forcing, variadics, and `pass_object_size`.
- Important symbols/config: top-level `A/B/D`, then namespaces `noninline_nonvirt`, `noninline_virt`, `inalloca_nonvirt`, `inalloca_virt`, `inline_nonvirt`, `inline_virt`; helper types `Q`, `Z`.
- Dependencies/integration: multiple triples and ABI families; checks ctor variants (`CI1`/`CI2` on Itanium), MSABI forwarding, forced inlining for unsupported non-inlined cleanup semantics, VTT/vtable setup.
- Risks/study notes: very high-value ABI study file; many checks are intentionally implementation-shaped and brittle, but they document how Clang currently lowers inherited ctors in hard cases.
