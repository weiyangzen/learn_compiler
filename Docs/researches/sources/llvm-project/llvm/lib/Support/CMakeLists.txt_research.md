# Research: sources/llvm-project/llvm/lib/Support/CMakeLists.txt

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/CMakeLists.txt`
- Purpose: build script for `LLVMSupport` and related support subcomponents, including BLAKE3 and LSP.
- Important symbols/config: enforces no global constructors when possible; configures zlib/zstd imports, platform system libs, delay-load flags for Windows, optional integrated CRT allocator, AIX define handling, and `add_llvm_component_library(LLVMSupport ...)` with the full source list and `$<TARGET_OBJECTS:LLVMSupportBlake3>`.
- Dependencies: CMake feature tests, platform variables, imported compression/Z3 targets, `add_subdirectory(BLAKE3)` and `add_subdirectory(LSP)`.
- Integration role: central link/config surface for LLVM’s support library.
- Risks: it mutates global `CMAKE_CXX_FLAGS` during the global-constructor probe, and allocator integration contains strict path/runtime assumptions with `FATAL_ERROR` exits. Windows-specific delay-load handling has special cases for Swift and IntelLLVM.
- Study notes: this file is where the BLAKE3 assembly object target is pulled into `LLVMSupport`, so ABI/toolchain issues there surface here first.
