# Research: sources/llvm-project/llvm/include/llvm/IR/BuiltinGCs.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/BuiltinGCs.h`
- Declares link-forcing entry points for builtin garbage-collector support components.
- Public surface is minimal: `linkAllBuiltinGCs()`, `linkOcamlGCPrinter()`, and `linkErlangGCPrinter()`.
- The comment explicitly says these are legacy “hack functions” and that collector instances are no longer useful on their own; current purpose is mainly ensuring relevant plugins/objects are linked.
- Integration role is build/link-time, not IR semantics: clients call these to pull optional GC-related implementations into a final binary.
- Risk/study note: this header exposes side-effectful linkage hooks without type-level representation of what gets registered, so behavior is discoverable only in out-of-line definitions.
