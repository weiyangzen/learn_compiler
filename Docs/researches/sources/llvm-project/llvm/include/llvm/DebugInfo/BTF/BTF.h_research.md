# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTF.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTF.h`
Purpose: structural definition of `.BTF` and `.BTF.ext` binary layout.

Key symbols/config: header structs (`Header`, `ExtHeader`), constant sizes, `TypeKinds`, bit flags, record structs for enums/arrays/members/params/func info/line info/field relocations, relocation kind enum, and typed `TrailingObjects` wrappers (`ArrayType`, `StructType`, `EnumType`, `Enum64Type`). Dependencies/integration: core ABI contract for BPF backend emission and consumers like the parser/objdump context. Risks/study notes: many layouts depend on `CommonType::Info` bit packing and `getVlen()`; consumers must respect exact byte sizes and kind-specific tails.
