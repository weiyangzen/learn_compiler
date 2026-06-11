# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Serenity.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Serenity.cpp`
- Purpose: implements SerenityOS linker behavior and basic include/runtime policy.
- Important symbols: `tools::serenity::Linker::ConstructJob`, `Serenity::getSupportedSanitizers`, ctor, `AddClangSystemIncludeArgs`.
- Dependencies: `Generic_ELF`, common linker helpers, sanitizer/runtime helpers, VFS.
- Integration role: builds an `ld.lld`-style link with Serenity’s loader path, static/static-pie handling, startup objects, compiler-rt selection, optional `-lubsan`, and libc/libc++ linkage.
- Risks: startup-object fallback between compiler-rt `crtbegin/crtend` and file-path `crtbeginS/crtendS` is layout-sensitive; `-z pack-relative-relocs` assumes linker/loader support.
- Study notes: lean file; the main custom behavior is around start/end files and Serenity-specific loader/runtime policy.
