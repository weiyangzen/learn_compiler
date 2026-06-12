# Research: sources/llvm-project/bolt/lib/Target/AArch64/CMakeLists.txt

## Purpose
This file defines the AArch64 BOLT target library build. It wires LLVM link components, standalone table-generation support, source files, dependencies, private BOLT libraries, and include paths needed by the AArch64 MCPlus builder and symbolizer.

## Important APIs/Data Structures
`LLVM_LINK_COMPONENTS` includes `MC`, `MCDisassembler`, `Support`, `AArch64CodeGen`, and `AArch64Desc`. In standalone builds, `LLVM_TARGET_DEFINITIONS`, `LLVM_TABLEGEN_FLAGS`, `tablegen()`, and `add_public_tablegen_target(AArch64CommonTableGen)` generate instruction, register, system operand, and subtarget headers. `add_llvm_library(LLVMBOLTTargetAArch64 ...)` builds `AArch64MCPlusBuilder.cpp` and `AArch64MCSymbolizer.cpp`.

## Control Flow
CMake first sets LLVM component dependencies. If `BOLT_BUILT_STANDALONE` is true, it configures AArch64 TableGen inputs, generates required `.inc` files, creates the `AArch64CommonTableGen` target, and adds the current binary directory to includes. The library target is then declared with no export and without linking against the monolithic LLVM dylib. Finally, it links privately against `LLVMBOLTCore` and `LLVMBOLTUtils` and adds source and binary target include directories.

## Dependencies
The build depends on LLVM's AArch64 target sources and generated headers under `${LLVM_MAIN_SRC_DIR}/lib/Target/AArch64` and `${LLVM_BINARY_DIR}/lib/Target/AArch64`. The C++ sources depend on BOLT core and utility libraries plus LLVM MC, disassembler, codegen, and descriptor components.

## Integration Points
The resulting `LLVMBOLTTargetAArch64` library provides the target factory and symbolization support consumed by BOLT's target registry and binary rewriting pipeline. The standalone TableGen block lets BOLT build outside the full LLVM build tree while still using generated AArch64 instruction metadata.

## Risks
Missing TableGen outputs in standalone mode will break compilation because the source includes generated AArch64 metadata. Incorrect include-directory ordering could pick incompatible generated headers. Omitting `LLVMBOLTUtils` would break the AArch64 sources because they use target utility helpers in addition to BOLT core.

## Test/Build Signals
Configure should create `AArch64CommonTableGen` in standalone builds and `LLVMBOLTTargetAArch64` in selected-target builds. Compilation of `AArch64MCPlusBuilder.cpp` and `AArch64MCSymbolizer.cpp` is the key signal. Link failures around AArch64 descriptors, MC disassembly, or BOLT utility symbols indicate dependency drift.
