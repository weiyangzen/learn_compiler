# Research: sources/llvm-project/clang/lib/Driver/ToolChains/NetBSD.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/NetBSD.h`
- Purpose: declares NetBSD assembler/linker tool wrappers and the `NetBSD` toolchain overrides.
- Important symbols: `tools::netbsd::Assembler`, `tools::netbsd::Linker`, `toolchains::NetBSD`.
- Dependencies: extends `Generic_ELF`; exposes include-path, exception-model, sanitizer, unwind, and tool-builder overrides.
- Integration role: records NetBSD defaults such as no `math errno`, non-fragile ObjC ABI, asynchronous unwind tables, and target-specific linker/assembler builders.
- Risks: header-level defaults hide meaningful behavior in `NetBSD.cpp`, especially default stdlib and sanitizer support split by arch.
- Study notes: useful as a checklist of what NetBSD customizes versus generic ELF.
