# Research: sources/llvm-project/clang/test/Driver/ohos.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/ohos.c`
- Purpose: very broad OHOS/LiteOS driver suite covering toolchain defaults, linker and runtime selection, sanitizers, xray, LTO/ThinLTO plugin opts, multilib selection, profile runtime, pthread handling, and target-specific max page size.
- Important configuration: validates musl dynamic linker names, `Scrt1.o`/`crti.o`/`clang_rt.crtbegin.o`, builtins runtime paths, `-pie` defaults, static/shared/relocatable modes, runtime rejection of `libgcc`, sanitizer and xray runtime archives, multilib directory naming (`a7_soft`, `a7_softfp_neon-vfpv4`, etc.), and `-z max-page-size`.
- Dependencies/integration: depends on `%S/Inputs/ohos_native_tree`; this is the main OHOS C driver contract.
- Risks/study notes: dense and highly integration-focused. Multilib and sanitizer path assertions are especially brittle but valuable.
