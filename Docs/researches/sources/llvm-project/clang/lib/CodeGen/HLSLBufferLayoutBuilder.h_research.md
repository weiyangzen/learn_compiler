# Research: sources/llvm-project/clang/lib/CodeGen/HLSLBufferLayoutBuilder.h

Source group: `group-004890-2e51079731e8`
Grouped report: `Docs/researches/groups/group-004890-2e51079731e8_research.md`

## `sources/llvm-project/clang/lib/CodeGen/HLSLBufferLayoutBuilder.h`
- Purpose: declares the HLSL buffer layout builder API used to derive padded LLVM memory layouts for structs, arrays, matrices, and nested types.
- Important symbols:
  - `HLSLBufferLayoutBuilder(CodeGenModule&)` stores the codegen context.
  - `layOutStruct`, `layOutArray`, `layOutMatrix`, `layOutType` are the public entry points.
  - `padArrayElements` is the private helper encoding row-boundary padding for arrays.
- Dependencies/configuration:
  - Uses Clang AST type nodes (`RecordType`, `ConstantArrayType`, `ConstantMatrixType`, `QualType`) and LLVM derived types.
  - Relies on `CGHLSLOffsetInfo` and `CodeGenModule`, with comments documenting `packoffset` handling.
- Integration role:
  - Thin interface layer over the `.cpp` implementation; callers request ABI/layout-oriented LLVM types without needing the padding logic inline.
- Risks:
  - The header visibly has duplicate forward declarations of `CGHLSLOffsetInfo`.
  - No include guard is present in the provided source, so correctness depends on include discipline elsewhere or non-shown build conventions.
- Study notes:
  - Comments are useful here: they state the intended semantics for explicit offset info more clearly than the implementation alone.
