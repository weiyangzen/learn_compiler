# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILConstants.h

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILConstants.h`
- Purpose: exposes generated DXIL opcode/class/parameter enums and a compact attribute bit-struct API.
- Important symbols: `enum class OpCode`, `OpCodeClass`, `OpParamType`, `struct Attributes`, plus `operator|` and `operator|=`.
- Dependencies: all enum members and fields come from `DXILOperation.inc`.
- Integration role: shared constants/header used by DXIL builder and likely other lowering/encoding code to avoid hardcoding opcode metadata.
- Risks/study notes: attribute representation is source-generated boolean fields, so adding/removing attributes in TableGen changes this ABI-like header.
