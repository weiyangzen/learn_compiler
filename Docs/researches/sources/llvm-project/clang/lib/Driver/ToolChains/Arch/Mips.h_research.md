# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/Mips.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/Mips.h`
Purpose: declares the MIPS helper surface and the local `IEEE754Standard`/`FloatABI` types. Important API: CPU/ABI resolution, float ABI, target features, ABI suffix conversion, NaN/FPXX queries, and hazard checks. Study note: most downstream MIPS toolchain code should treat this header as the authoritative policy interface rather than duplicating ABI inference.
