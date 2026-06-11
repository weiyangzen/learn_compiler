# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DIEHash.cpp

Source group: `group-006270-9b65b0e1e917`
Grouped report: `Docs/researches/groups/group-006270-9b65b0e1e917_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DIEHash.cpp`
- Purpose: implements DWARF4-style DIE hashing/signature generation for compile units and types using MD5 over a normalized DIE description.
- Important symbols:
  - `addString`, `addULEB128`, `addSLEB128`: low-level normalized byte feed into the hash.
  - `addParentContext`: hashes enclosing namespace/type context.
  - `collectAttributes`, `hashAttributes`, `hashAttribute`: select and order hash-relevant attributes.
  - `hashDIEEntry`, `hashShallowTypeReference`, `hashRepeatedTypeReference`, `hashRawTypeReference`: handle referenced DIEs, including declaration/definition-stable shallow hashing.
  - `hashBlockData`, `hashLocList`: special handling for block-like data and `.debug_loc` references.
  - `computeHash`, `computeCUSignature`, `computeTypeSignature`: entry points.
- Dependencies:
  - Depends on `DIE`, `DwarfCompileUnit`, `DwarfDebug`, `AsmPrinter`, `DebugLocStream`, and `DIEHashAttributes.def`.
  - Uses `HashingByteStreamer` to reuse DWARF location-list emission logic for hashing.
- Integration role:
  - Produces signatures for type/CU identity, especially relevant to DWARF type units / split DWARF style deduplication.
  - Normalizes some distinctions away, e.g. repeated references and named shallow references.
- Risks / edge cases:
  - Several value kinds are explicitly unsupported and end in `llvm_unreachable`; callers must not feed unexpected forms.
  - The algorithm intentionally departs from raw DIE bytes; changes to attribute ordering or supported forms can alter compatibility.
  - `hashLocList` relies on emitted location-list content, so changes in loclist encoding affect signatures.
- Study notes:
  - The spec mapping is annotated in comments; compare `computeHash` and `hashDIEEntry` against DWARF 4 section 7.27.
  - `Numbering` is central: it prevents infinite recursion and creates stable backreferences with `'R'`.
