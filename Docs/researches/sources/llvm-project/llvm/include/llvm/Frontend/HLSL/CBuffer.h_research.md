# Research: sources/llvm-project/llvm/include/llvm/Frontend/HLSL/CBuffer.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/CBuffer.h`
- Purpose: utilities for reading and manipulating HLSL constant-buffer metadata embedded in LLVM IR.
- Core types: `CBufferMember` (`GlobalVariable*` plus byte offset), `CBufferMapping` (buffer handle plus members), `CBufferMetadata`.
- Main API: `CBufferMetadata::get(Module&, function_ref<bool(Type*)> IsPadding)` returns parsed metadata if present; iterator access exposes collected mappings; `eraseFromModule()` removes metadata.
- Dependencies: LLVM IR types (`Module`, `GlobalVariable`, `NamedMDNode`), `DataLayout`, derived types, `SmallVector`, `optional`.
- Integration role: frontends/passes can recover original cbuffer layout, likely filtering padding via the caller-supplied predicate.
- Study notes: constructor is private and population is hidden, so the authoritative parse logic is out-of-line; visible API suggests metadata is optional and module-local.
