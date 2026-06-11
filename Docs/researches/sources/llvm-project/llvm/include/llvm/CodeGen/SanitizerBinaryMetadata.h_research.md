# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SanitizerBinaryMetadata.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SanitizerBinaryMetadata.h`
Declares `MachineSanitizerBinaryMetadataPass`, a required machine pass. Dependency is `MachinePassManager`. Integration role: machine-level emission/attachment of sanitizer-related binary metadata. Study note: this header exposes no properties or analyses, so ordering relative to assembly emission/instrumentation must be learned elsewhere.
