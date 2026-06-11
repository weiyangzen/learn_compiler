# Research: sources/llvm-project/clang/lib/Driver/ToolChains/PPCLinux.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/PPCLinux.h`
- Purpose: declares PowerPC/Linux overrides and private ABI capability probes.
- Important symbols: `PPCLinuxToolChain`, `SupportIEEEFloat128`, `supportIBMLongDouble`.
- Dependencies: `Linux` base.
- Integration role: signals that PPC/Linux customization is focused on include wrappers plus floating-point ABI compatibility checks.
- Risks: private helpers imply policy complexity that callers cannot directly query except through ctor diagnostics.
- Study notes: read with the `.cpp` file; the header is intentionally narrow.
