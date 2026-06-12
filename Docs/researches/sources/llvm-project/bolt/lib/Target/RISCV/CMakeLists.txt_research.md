# Research: sources/llvm-project/bolt/lib/Target/RISCV/CMakeLists.txt

## Purpose
This file defines the RISC-V BOLT target library build. It configures LLVM components, optional standalone TableGen generation, source files, BOLT library dependencies, and include paths for `RISCVMCPlusBuilder.cpp`.

## Important APIs/Data Structures
`LLVM_LINK_COMPONENTS` includes `MC`, `Support`, and `RISCVDesc`. Standalone builds set `LLVM_TARGET_DEFINITIONS` to `RISCV.td`, add the RISC-V target directory to `LLVM_TABLEGEN_FLAGS`, generate instruction/register/searchable/subtarget `.inc` files, and create `RISCVCommonTableGen`. `add_llvm_library(LLVMBOLTTargetRISCV ...)` builds the target library from `RISCVMCPlusBuilder.cpp`.

## Control Flow
CMake sets component dependencies first. Under `BOLT_BUILT_STANDALONE`, it runs the copied RISC-V TableGen sequence and exposes the generated include directory. It then declares `LLVMBOLTTargetRISCV` with `NO_EXPORT` and `DISABLE_LLVM_LINK_LLVM_DYLIB`, adds the TableGen target dependency, links privately against `LLVMBOLTCore`, and includes source and generated RISC-V target directories.

## Dependencies
The file depends on LLVM's RISC-V target descriptions and generated metadata. The C++ builder depends on BOLT core and LLVM MC/support/RISC-V descriptor components. Unlike AArch64 and X86, this target library does not link `LLVMBOLTUtils` here.

## Integration Points
`LLVMBOLTTargetRISCV` contributes the RISC-V `MCPlusBuilder` factory to BOLT when RISC-V is in `BOLT_TARGETS_TO_BUILD`. The standalone TableGen path is the bridge for building this target in a BOLT-only build tree.

## Risks
RISC-V generated header names must stay aligned with LLVM's target TableGen outputs. Missing `RISCVCommonTableGen` or incorrect include paths will surface as compile failures. If future RISC-V builder code starts using utility-library symbols, this CMake target will need a matching `LLVMBOLTUtils` dependency.

## Test/Build Signals
The expected build products are `RISCVCommonTableGen` in standalone mode and `LLVMBOLTTargetRISCV` whenever RISC-V is selected. Compiler errors about `RISCVGen*.inc` files indicate TableGen/include problems. Link errors around BOLT core interfaces or LLVM RISC-V descriptors indicate component drift.
