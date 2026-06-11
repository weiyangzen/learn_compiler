# Research: sources/llvm-project/llvm/lib/CAS/OnDiskCommon.h

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/OnDiskCommon.h`
- Purpose: declares the shared on-disk CAS support API.
- Important symbols/configuration: `CASFormatVersion = "v1"`, mapping-size override API, locking wrappers, `preallocateFileTail()`, `getBootTime()`, and RAII `UniqueTempFile`.
- Integration role: forms the common contract consumed by allocator, graph DB, key-value DB, and validation code.
- Risks: comments note some APIs are not fully cross-platform replacements for `sys::fs` locking; callers need to tolerate unsupported cases.
- Study notes: the header is the quickest map of cross-cutting on-disk CAS concerns.
