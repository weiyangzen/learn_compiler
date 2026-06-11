# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MIMGInstructions.td

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MIMGInstructions.td`
- Purpose: TableGen source defining the AMDGPU MIMG/VIMAGE/VSAMPLE image-memory instruction families, their cross-generation encodings, operand layouts, opcode metadata tables, and optimization mapping tables.
- Important symbols/configuration: `MIMGEncoding` enum family; `MIMGBaseOpcode` properties (`Store`, `Atomic`, `Sampler`, `Gather4`, `Gradients`, `HasD16`, `MSAA`, `BVH`, `NoReturn`, `PointSampleAccel`); `MIMGInfoTable`, `MIMGDimInfoTable`, `ImageDimIntrinsicTable`; multiclasses for load/store/atomic/sample/gather/BVH/tensor instruction generation across gfx6-gfx13.
- Dependencies: extensive TableGen infrastructure (`GenericEnum`, `GenericTable`, `SearchIndex`, target predicates, register operands, sample/intrinsic descriptors defined elsewhere in included AMDGPU `.td` files).
- Integration role: this is the schema that drives generated assembler/disassembler/codegen metadata for image instructions, including renamed mnemonics, NSA variants, no-return atomics, intrinsic lookup tables, and peephole optimization mappings (`LZ`, `MIP`, `Bias`, `Offset`, `G16`).
- Risks/study notes: this file is dense and declarative; many “same opcode, different encoding/operand packing” cases are encoded through multiclasses, so bugs often come from predicate or addr-size generation rather than a single instruction definition. Partial-NSA handling on gfx11+ and renamed gfx12+ atomic mnemonics are especially worth tracing carefully.
