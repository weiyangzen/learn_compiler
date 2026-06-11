# Research: sources/llvm-project/clang/include/clang/Driver/ToolChain.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/ToolChain.h`
- Purpose: declares the per-target policy object that owns tools, search paths, multilib selection, runtime/library decisions, and target-specific command-line translation.
- Important symbols: enums for C++ stdlib, runtime lib, unwind lib, C stdlib, unwind-table level, RTTI/exceptions modes, file types; caches tools and selected multilibs; exposes argument translation (`TranslateArgs`, `TranslateOpenMPTargetArgs`, `TranslateXarchArgs`), tool selection, path lookup, compiler-rt helpers, sysroot/stdlib/include injection, offload library access, sanitizer support, debug defaults, target triple computation, and many platform-policy virtuals. `RegisterEffectiveTriple` scopes temporary effective-triple mutation.
- Dependencies/integration: the main target abstraction used by `Driver`, `Compilation`, `Tool`, sanitizer/XRay parsing, and offloading detectors.
- Risks: very wide API surface with many overridable defaults; mutable caches (`EffectiveTriple`, tools, sanitizer diagnostics state) mean callers must respect expected usage patterns.
- Study notes: together with `Driver.h`, this is the core driver extension point for platforms.
