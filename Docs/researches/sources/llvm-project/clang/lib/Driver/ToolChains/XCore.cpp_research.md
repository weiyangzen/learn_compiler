# Research: sources/llvm-project/clang/lib/Driver/ToolChains/XCore.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/XCore.cpp`
- Purpose: implements XCore assembler/linker invocation through the external `xcc` driver plus environment-variable-based header discovery.
- Important symbols: `tools::XCore::Assembler::ConstructJob`, `tools::XCore::Linker::ConstructJob`, `XCoreToolChain` ctor, `AddClangSystemIncludeArgs`, `addClangTargetOptions`, `AddClangCXXStdlibIncludeArgs`.
- Dependencies: `xcc` external tool, env vars `XCC_C_INCLUDE_PATH` and `XCC_CPLUS_INCLUDE_PATH`, generic driver helpers.
- Integration role: delegates assembly and linking to `xcc`, passes through a small set of options (`-g`, `-fverbose-asm`, `-fexceptions`, `-v`), disables standard system includes, and defaults `-fno-use-cxa-atexit`.
- Risks: almost everything depends on external toolchain/environment setup; no library args are emitted for C++ because `xcc` is expected to own that logic.
- Study notes: this is a delegation-heavy target; Clang acts mostly as frontend plus argument adapter.
