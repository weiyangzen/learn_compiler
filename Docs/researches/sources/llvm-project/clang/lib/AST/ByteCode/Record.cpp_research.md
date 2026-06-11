# Research: sources/llvm-project/clang/lib/AST/ByteCode/Record.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Record.cpp`
Implements `Record` construction-time fixups and lookup helpers. The constructor adjusts virtual-base offsets to live after non-virtual layout, builds base/virtual-base maps, and propagates the `HasPtrField` property through base classes.

Important symbols are the constructor, `getName`, `hasTrivialDtor`, `getBase`, and `getVirtualBase`. Dependencies are `ASTContext` for diagnostic printing and the base/field metadata built by `Program`.

Integration role: this file finalizes composite-type metadata after `Program` has assembled fields and bases. Risk/study note: base lookup uses assertions, so malformed or unsynchronized metadata fails hard rather than degrading gracefully.
