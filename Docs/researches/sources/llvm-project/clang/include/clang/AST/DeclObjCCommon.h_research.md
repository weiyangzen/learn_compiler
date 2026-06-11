# Research: sources/llvm-project/clang/include/clang/AST/DeclObjCCommon.h

Source group: `group-004768-727553122221`
Grouped report: `Docs/researches/groups/group-004768-727553122221_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclObjCCommon.h`

- Purpose: shared Objective-C declaration constants used by AST/Sema, currently focused on property attributes.
- Important symbols/configuration: `ObjCPropertyAttribute::Kind` is a bitmask enum for `readonly`, `getter`, `assign`, `retain`, `copy`, `nonatomic`, `atomic`, `weak`, `strong`, `unsafe_unretained`, nullability-related bits, `class`, and `direct`; `NumObjCPropertyAttrsBits = 16` is the storage contract for bitfields that embed these flags.
- Dependencies: standalone except for namespace placement; consumed by `DeclObjC.h` bitfields and likely other AST/Sema code.
- Integration role: centralizes the ABI-like numeric encoding of property attributes, with an explicit note that it must stay synchronized with LLVM DWARF Apple property attributes and the Clang C API.
- Risks: this file is effectively a cross-component compatibility boundary. Reordering or adding flags without updating `NumObjCPropertyAttrsBits`, DWARF mappings, and C API consumers would silently break serialization/debug info/tooling expectations.
- Study notes: treat the enum values as externally visible encodings, not just internal conveniences.
