# Research: sources/llvm-project/clang/lib/Driver/ToolChains/FreeBSD.h

Source group: `group-004904-47228f610c3b`
Grouped report: `Docs/researches/groups/group-004904-47228f610c3b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/FreeBSD.h`
- Purpose: declares the FreeBSD tool wrappers and `toolchains::FreeBSD` specialization over `Generic_ELF`.
- Important symbols/configuration: `tools::freebsd::Assembler` and `Linker` are direct binutils-style tools. `FreeBSD` defaults to `compiler-rt`, `libc++`, DWARF v4, standalone/full debug info, `ld.lld`, async unwind tables, non-`math errno`, non-fragile ObjC ABI, and AArch64 outline atomics enabled.
- Dependencies/integration: extends `Generic_ELF`, so most ELF/GNU behavior comes from the generic layer and this header only advertises the FreeBSD overrides implemented in `FreeBSD.cpp`.
- Risks/study notes: header-level defaults explain several platform policies before reading the implementation, especially why FreeBSD prefers `ld.lld` and standalone debug info.
