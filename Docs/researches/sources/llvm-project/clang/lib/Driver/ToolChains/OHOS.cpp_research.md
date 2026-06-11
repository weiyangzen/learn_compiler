# Research: sources/llvm-project/clang/lib/Driver/ToolChains/OHOS.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/OHOS.cpp`
- Purpose: implements the OpenHarmony/OHOS ELF toolchain, especially multiarch/multilib path selection, libc++/compiler-rt policy, and hardened linker defaults.
- Important symbols: `findOHOSMuslMultilibs`, `findOHOSMultilibs`, `OHOS::getMultiarchTriple`, ctor, `computeSysRoot`, `getRuntimePaths`, `getDynamicLinker`, `addExtraOpts`, `getCompilerRT`.
- Dependencies: ARM float-ABI helpers, generic ELF helpers, multilib APIs, VFS/path APIs, profiler hook naming via `InstrProf`.
- Integration role: chooses multilibs from CPU/FPU/float ABI, resolves sysroot and runtime dirs, wires libc++/compiler-rt only, emits musl dynamic linker names, and adds linker hardening flags like `-z now`, `-z relro`, build-id, dtags, and page size policy.
- Risks: many path conventions are OHOS-packaging-specific; `computeSysRoot` can collapse to empty string; supported sanitizer list is broad but comments indicate incomplete TSAN/HWASAN coverage.
- Study notes: this file is mostly path and policy plumbing; the interesting bits are multilib flag synthesis and how resource-dir runtimes are preferred over sysroot libs.
