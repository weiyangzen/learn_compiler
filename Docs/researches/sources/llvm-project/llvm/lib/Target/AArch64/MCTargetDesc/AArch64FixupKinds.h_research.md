# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64FixupKinds.h

Source group: `group-006425-2fff6902d14b`
Grouped report: `Docs/researches/groups/group-006425-2fff6902d14b_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64FixupKinds.h`
- Purpose: defines the AArch64 target-specific `MCFixupKind` enum used by assembler/backend/object-writer code.
- Important symbols: fixups cover ADR/ADRP 21-bit PC-relative immediates, add-immediate 12-bit fields, scaled load/store 12-bit offsets for sizes 1/2/4/8/16, literal-load 19-bit PC-relative offset, `movw`, and branch/call fixups for 9/14/16/19/26-bit encodings.
- Integration role: this enum is the shared contract across `AArch64AsmBackend.cpp` and `AArch64ELFObjectWriter.cpp`. The backend comment explicitly requires table order to match this declaration.
- Notes on semantics: comments distinguish cases that are instruction-encoding-equivalent but relocation-distinct, such as `fixup_aarch64_pcrel_branch26` vs `fixup_aarch64_pcrel_call26`, and `branch16` being pointer-authentication-only with no relocation generation.
- Risks/study notes: ordering matters because fixup-info tables index by enum ordinal. The `fixup_aarch64_movw` comment is still `FIXME`, which signals the declaration is less descriptive than the implementation paths that use it.
