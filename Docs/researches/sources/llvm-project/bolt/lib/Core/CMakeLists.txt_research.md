# Research: sources/llvm-project/bolt/lib/Core/CMakeLists.txt

## Purpose
This CMake file defines the `LLVMBOLTCore` library target and its LLVM/component dependencies. It is the build manifest for BOLT's core implementation layer, including binary context/function/section handling, emission, call graphs, debug metadata, relocation logic, layout utilities, and MC instruction helpers.

## Important APIs/Data Structures
- `set(LLVM_LINK_COMPONENTS ...)`: declares LLVM component dependencies required by the core library.
- `add_llvm_library(LLVMBOLTCore ...)`: declares the core library source list and build properties.
- `target_link_libraries(LLVMBOLTCore PRIVATE LLVMBOLTUtils)`: links BOLT utility support privately into the core library.
- Key listed sources relevant to this work item are `BinaryEmitter.cpp`, `BinaryFunction.cpp`, `BinaryFunctionCallGraph.cpp`, `BinaryFunctionProfile.cpp`, `BinarySection.cpp`, and `CallGraph.cpp`.
- Build attributes include `NO_EXPORT` and `DISABLE_LLVM_LINK_LLVM_DYLIB`, indicating an internal-style library that is not exported and is not linked through the monolithic LLVM dylib path.

## Control Flow
CMake first records required LLVM link components: DWARF debug info, demangling, MC/disassembler, object support, binary format, asm printer, and target parser support.

It then creates `LLVMBOLTCore` with a fixed source list covering core BOLT subsystems. The source list is explicit rather than globbed, so adding/removing implementation files requires editing this manifest.

After target creation, it adds a private dependency on `LLVMBOLTUtils`.

## Dependencies
- LLVM components: `DebugInfoDWARF`, `DebugInfoDWARFLowLevel`, `Demangle`, `MC`, `MCDisassembler`, `Object`, `Support`, `BinaryFormat`, `AsmPrinter`, and `TargetParser`.
- External/private library dependency: `${LLVM_PTHREAD_LIB}` via `LINK_LIBS`.
- BOLT internal dependency: `LLVMBOLTUtils`.
- The file assumes LLVM's CMake macros such as `add_llvm_library` are available from the surrounding LLVM build.

## Integration Points
- Parent LLVM/BOLT build configuration discovers this file when adding the BOLT core subdirectory.
- Other BOLT components link against `LLVMBOLTCore` to access core binary-analysis and transformation functionality.
- The explicit source list is the integration point for new core `.cpp` files; missing files compile nowhere, and stale entries break configuration/builds.

## Risks
- Source list drift is the main risk. A new implementation file must be added here, and a removed/renamed file must be removed here.
- Component dependency drift can surface as link errors when core code starts using a new LLVM library API without adding the corresponding `LLVM_LINK_COMPONENTS` entry.
- `DISABLE_LLVM_LINK_LLVM_DYLIB` may affect build/link expectations in configurations that otherwise prefer the monolithic LLVM shared library.

## Test/Build Signals
- Primary signal is successful CMake configuration and build of the `LLVMBOLTCore` target.
- Link failures identify missing LLVM components, missing private libraries, or source-list inconsistencies.
- This file itself has no runtime behavior; validation comes from building downstream BOLT tools and tests that depend on `LLVMBOLTCore`.
