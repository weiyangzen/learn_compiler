# Research: sources/llvm-project/clang/lib/Driver/ToolChains/UEFI.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/UEFI.cpp`
- Purpose: implements a UEFI toolchain centered on `lld-link`-style PE/COFF linking and minimal include handling.
- Important symbols: `UEFI` ctor, `buildLinker`, `AddClangSystemIncludeArgs`, `tools::uefi::Linker::ConstructJob`.
- Dependencies: Windows-style linker flags, sanitizer/XRay/profile runtime helpers, stdlib include path helper.
- Integration role: sets PE output defaults for UEFI apps (`/subsystem:efi_application`, `/entry:EfiMain`, `/tsaware:no`), maps debug and reproducibility flags, optionally adds runtimes, and normalizes `-fuse-ld=lld` to `lld-link`.
- Risks: libc/runtime support is mostly TODO; output assumptions are tailored to TianoCore conventions and may not fit alternative firmware environments.
- Study notes: this is a linker-only target integration; include handling is intentionally minimal.
