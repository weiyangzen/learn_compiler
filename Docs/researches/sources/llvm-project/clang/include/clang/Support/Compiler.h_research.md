# Research: sources/llvm-project/clang/include/clang/Support/Compiler.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Support/Compiler.h`
- Defines Clang export/visibility annotation macros (`CLANG_ABI`, `CLANG_TEMPLATE_ABI`, `CLANG_EXPORT_TEMPLATE`, `CLANG_ABI_NOT_EXPORTED`) on top of LLVM compiler support.
- Behavior varies by build mode and platform: static builds disable exports, Windows uses `dllimport`/`dllexport`, ELF/Mach-O/WASM mostly use default visibility.
- ABI relevance: public headers and explicit template instantiations depend on these macros to produce correct shared-library symbol visibility.
