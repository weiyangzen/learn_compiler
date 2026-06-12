# Research: sources/llvm-project/bolt/lib/Target/X86/CMakeLists.txt

## Purpose
This file defines the X86 BOLT target library build. It configures LLVM components, standalone TableGen generation, source files, target dependencies, private BOLT libraries, and include paths for the X86 MCPlus builder and symbolizer.

## Important APIs/Data Structures
`LLVM_LINK_COMPONENTS` includes `MC`, `MCDisassembler`, `Support`, and `X86Desc`. In standalone builds, TableGen generates `X86GenInstrInfo.inc`, `X86GenMnemonicTables.inc`, `X86GenRegisterInfo.inc`, and `X86GenSubtargetInfo.inc`, then exposes `X86CommonTableGen`. `add_llvm_library(LLVMBOLTTargetX86 ...)` builds `X86MCPlusBuilder.cpp` and `X86MCSymbolizer.cpp`.

## Control Flow
CMake establishes LLVM component dependencies, conditionally generates X86 TableGen files for standalone builds, creates the BOLT X86 target library, declares a dependency on `X86CommonTableGen`, links privately to `LLVMBOLTCore` and `LLVMBOLTUtils`, and adds source and generated X86 include directories.

## Dependencies
The target depends on LLVM X86 target descriptions and generated metadata. It also depends on BOLT core and utility libraries because the X86 builder/symbolizer use shared rewriting and helper APIs. The mnemonic table generation uses `-asmwriternum=1`, matching the X86 assembly writer metadata expected by the target code.

## Integration Points
`LLVMBOLTTargetX86` is included through the parent target dispatcher when X86 is selected. It supplies X86-specific instruction analysis and symbolization to BOLT's rewriting pipeline. The standalone block supports building the target outside a full LLVM build while preserving generated target metadata.

## Risks
Generated instruction info is requested with `-instr-info-expand-mi-operand-info=0`; changing this flag can affect the shape of metadata consumed by the builder. Missing mnemonic or register generated headers will break compilation. Removing `MCDisassembler` or `LLVMBOLTUtils` can cause link failures when symbolizer or builder code is included.

## Test/Build Signals
Successful CMake configure should include `X86CommonTableGen` in standalone mode and build `LLVMBOLTTargetX86` when selected. Compile failures mentioning `X86Gen*.inc` point to TableGen or include issues. Link failures involving X86 descriptor or disassembler symbols point to `LLVM_LINK_COMPONENTS` drift.
