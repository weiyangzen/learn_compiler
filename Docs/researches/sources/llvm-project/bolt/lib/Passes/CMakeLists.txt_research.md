# Research: sources/llvm-project/bolt/lib/Passes/CMakeLists.txt

## Purpose
`CMakeLists.txt` defines the `LLVMBOLTPasses` library target and enumerates the pass implementation files compiled into it. It also declares linkage to BOLT core/util libraries and LLVM components required by the pass layer.

## Important APIs/Data Structures
- `add_llvm_library(LLVMBOLTPasses ...)` creates the pass library.
- The source list includes the files in this work item plus many other BOLT passes such as inlining, instrumentation, splitting, shrink wrapping, and validation.
- `NO_EXPORT` and `DISABLE_LLVM_LINK_LLVM_DYLIB` configure library export/linkage behavior.
- `LINK_LIBS` adds `${LLVM_PTHREAD_LIB}`.
- `LINK_COMPONENTS` adds `AsmPrinter`, `MC`, `Support`, `TargetParser`, and `TransformUtils`.
- `target_link_libraries` links `LLVMBOLTPasses` privately against `LLVMBOLTCore` and `LLVMBOLTUtils`.

## Control Flow
CMake processes the source list to build a single library containing BOLT pass implementations. LLVM components are resolved through LLVM's CMake infrastructure, then private BOLT dependencies are attached after target creation.

## Dependencies
The target depends on LLVM build macros, pthread support, LLVM MC/AsmPrinter/support components, and the BOLT core/util libraries. The file-level source list is the integration contract for whether a pass implementation participates in normal builds.

## Integration Points
Any new pass implementation under `bolt/lib/Passes` must be added here to compile into `LLVMBOLTPasses`. Build failures in this target usually surface missing includes, missing LLVM component dependencies, or unresolved BOLT core/util symbols.

## Risks
- Source-list drift can leave an implemented pass unbuilt.
- Adding code that depends on a new LLVM component requires updating `LINK_COMPONENTS`.
- The explicit source list means renames or removals must be reflected manually.

## Test/Build Signals
The primary signal is configuring and building the LLVM/BOLT target that includes `LLVMBOLTPasses`. Link errors indicate dependency mismatches; compile errors indicate source-list or include/API breakage. There are no runtime tests directly in this CMake file.
