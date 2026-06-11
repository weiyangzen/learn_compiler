# Research: sources/llvm-project/clang/lib/Driver/ToolChains/UEFI.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/UEFI.h`
- Purpose: declares the UEFI linker tool and toolchain defaults.
- Important symbols: `tools::uefi::Linker`, `toolchains::UEFI`.
- Dependencies: `ToolChain`.
- Integration role: sets native LLVM support, async unwind tables, PIC forced true, CodeView as default debug format, and exposes system-include and linker-builder overrides.
- Risks: defaults align UEFI with PE/COFF expectations, not generic ELF semantics.
- Study notes: the header makes clear the main specialization is linker/debug-format policy.
