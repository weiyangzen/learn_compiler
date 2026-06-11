# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenRecordLayout.h

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenRecordLayout.h`
- Purpose: defines CIR record-layout metadata structures used after AST-to-CIR record lowering.
- Important symbols:
  - `CIRGenBitFieldInfo` stores bitfield access metadata: bit offset/size, storage size/type/offset, and AAPCS volatile variants.
  - `CIRGenRecordLayout` stores complete/base-subobject `cir.record` types, field index maps, base maps, bitfield maps, and zero-initializability flags.
  - Accessors like `getCIRFieldNo`, `getNonVirtualBaseCIRFieldNo`, and `getBitFieldInfo` are the main consumers’ interface.
- Dependencies: Clang AST decls, `clang::CharUnits`, CIR types, LLVM containers.
- Integration role: this is the persistent ABI/layout description consumed by later codegen, especially member access, zero-init decisions, and base-subobject lowering.
- Risks:
  - Bitfield metadata is compact and target-sensitive; any mismatch between builder and consumer interpretation will miscompile accesses.
  - `getCIRFieldNo`/`getBitFieldInfo` assert aggressively on missing entries.
- Study notes: the header comments are unusually valuable; they explain the intended CIR representation of packed bitfields and how `cir.get_bitfield` / `cir.set_bitfield` are expected to use the metadata.
