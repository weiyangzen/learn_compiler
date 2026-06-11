# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Fuchsia.cpp

Source group: `group-004904-47228f610c3b`
Grouped report: `Docs/researches/groups/group-004904-47228f610c3b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Fuchsia.cpp`
- Purpose: implements Fuchsia linker/static archive jobs and the `Fuchsia` toolchain’s multilib, include path, runtime, and sanitizer policy.
- Important symbols/configuration: `fuchsia::Linker::ConstructJob` emits a hardened linker configuration (`-z max-page-size=4096`, `-z now`, hidden start/stop visibility, LLD-only `relr` packing, PIE by default, `--hash-style=gnu`, `--eh-frame-hdr`). It adjusts the dynamic linker path based on shared sanitizer runtimes, supports AArch64 erratum fixup, and uses `Scrt1.o` for non-shared startup. `fuchsia::StaticLibTool::ConstructJob` wraps deterministic `llvm-ar rcsD` output and deletes preexisting archives first.
- Dependencies/integration: constructor builds `Multilibs` for `noexcept`, `asan`, `hwasan`, and `compat` (`-fc++-abi=itanium`), filters them by filesystem presence, and prepends selected library paths. Include logic uses `C_INCLUDE_DIRS`, sysroot includes, and libc++ version detection under `../include`, with multilib-aware target directories. Runtime helpers come from common driver helpers (`addLTOOptions`, `AddRunTimeLibs`, sanitizer/XRay/profile runtime helpers).
- Risks/study notes: multilib selection is filesystem-driven and only as good as the discovered stdlib layout; Fuchsia rejects non-`libc++` stdlibs and non-`compiler-rt`/`platform` runtime libraries; sanitizer dependency handling is intentionally different from ELF/Linux because Fuchsia relies on `.deplibs`.
