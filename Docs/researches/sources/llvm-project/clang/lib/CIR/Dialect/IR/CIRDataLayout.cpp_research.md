# Research: sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRDataLayout.cpp

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRDataLayout.cpp`
- Purpose: implements CIR’s wrapper over MLIR data layout queries.
- Important symbols: `CIRDataLayout::CIRDataLayout`, `reset`, `getAlignment`, `getTypeSizeInBits`.
- Core behavior: reads endianness and program address space from the module’s data layout spec, delegates ABI/preferred alignment and size queries to MLIR `DataLayout`, and special-cases CIR `RecordType` sizing through its own helper.
- Dependencies: `CIRDataLayout.h`, `CIRTypes.h`, MLIR `DataLayoutSpecInterface`, CIR `MissingFeatures`.
- Integration role: provides size/alignment facts used by codegen and type lowering; `CIRGenerator::Initialize` sets the module’s layout, after which this class becomes the query interface.
- Risks: address-space-sensitive layout is explicitly unsupported; comments note incomplete handling for unions and reliance on CIR/MLIR layout agreement. Any target with nontrivial address-space layout rules is a likely pressure point.
- Study notes: pair this with the module data-layout setup in `CIRGenerator.cpp` and with code such as vtable/global alignment computation in `CIRGenVTables.cpp`.
