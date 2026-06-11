# Research: sources/llvm-project/llvm/examples/Bye/CMakeLists.txt

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/Bye/CMakeLists.txt`
Purpose: build/install logic for the `Bye` pass plugin example. Important configuration: warns if `LLVM_BYE_LINK_INTO_TOOLS=ON`, skips Windows/Cygwin, uses `add_llvm_pass_plugin(Bye ... BUILDTREE_ONLY)` with `intrinsics_gen` dependency, then installs to `LLVM_EXAMPLES_INSTALL_DIR`. Dependencies: plugin-support macros and non-Windows shared-library semantics allowing unresolved LLVM references. Integration role: demonstrates the packaging pattern for pass plugins built against in-tree LLVM. Risks: Windows is skipped because DLL undefined references are not tolerated, which is an ABI/loading constraint rather than a source-level preference. Study notes: this file documents why plugin linking behavior differs across platforms.
