# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFCORE.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFCORE.h`
Purpose: shared constants and helpers for BPF CO-RE relocation support.
Important symbols/configuration: enums for type-id/type-info/enum-value flags; attributes `AmaAttr = "btf_ama"` and `TypeIdAttr = "btf_type_id"`; global `SeqNum`; helpers to insert/remove passthrough and preserve-access calls.
Dependencies: LLVM IR instruction forward declarations.
Integration role: common contract between CO-RE lowering, optimization barriers, and later IR cleanup/checking passes.
Risks: attribute strings and seqnum semantics are effectively part of intra-backend protocol.
Study notes: small but central glue for CO-RE handling.
