# Research: sources/llvm-project/clang/utils/TableGen/CIRLoweringEmitter.cpp

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/TableGen/CIRLoweringEmitter.cpp`
Purpose: TableGen backend that emits CIR-to-ABI and CIR-to-LLVM lowering pattern class declarations plus helper registries.
Important symbols: global accumulation buffers, `GetOpCppClassName`, `GenerateABILoweringPattern`, `GenerateLLVMLoweringPattern`, `parseCustomLoweringCtor`, `GenerateAttrToValueVisitor`, and `EmitCIRLowering`.
Dependencies/integration: consumes TableGen records like `CIR_Op`, `EnumAttr`, and `CIR_Attr`, generating C++ pattern classes for MLIR/CIR lowering passes.
Risks/study notes: state is stored in file-scope vectors/strings, so generation is single-shot style; mutually exclusive `llvmOp` vs custom constructor is enforced with `PrintFatalError`, and unsupported attr cases emit runtime errors in generated code.
