# Research: sources/llvm-project/llvm/cmake/modules/CrossCompile.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/CrossCompile.cmake`
- Purpose: manages auxiliary native/cross build trees and native-tool bootstrapping used for cross-compilation or optimized host tools.
- Important symbols/configuration: `llvm_create_cross_target`, `get_native_tool_path`, `build_native_tool`; per-target cache vars `CROSS_TOOLCHAIN_FLAGS_<target>` and `CROSS_TOOLCHAIN_FLAGS_<project>_<target>`; custom targets `CREATE_*`, `CONFIGURE_*`.
- Dependencies/integration: includes `AddLLVM` and `LLVMExternalProjectUtils`; propagates many top-level LLVM settings into the secondary configure invocation, including projects/runtimes/targets/toolchain flags and optional external project source dirs.
- Risks/study notes: much of the design depends on path/string propagation into a separate configure step, so quoting and semicolon escaping are critical. Native-tool output paths are generator-dependent and hardcode `Release` for multi-config generators.
