# Research: sources/llvm-project/llvm/lib/TableGen/JSONBackend.cpp

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/TableGen/JSONBackend.cpp`
- Purpose: emits a machine-readable JSON representation of parsed TableGen defs/classes.
- Important symbols: `JSONEmitter`, especially `translateInit(const Init&)`, which maps concrete `Init` subclasses to JSON primitives/arrays and encodes more complex forms with a `"kind"` discriminator and `"printable"` fallback. Entry point is `llvm::EmitJSON`.
- Output structure: root object has `"!tablegen_json_version"`, one object per def keyed by record name, and `"!instanceof"` mapping class names to instance-name arrays. Per-def metadata includes `"!fields"`, `"!superclasses"`, `"!name"`, `"!anonymous"`, and `"!locs"`.
- Dependencies: LLVM JSON support, casting utilities, `RecordKeeper`/`RecordVal`, and global `SrcMgr` for location strings.
- Integration role: backend for tooling/automation that wants stable machine-readable TableGen output instead of textual dumps.
- Risks/study notes: only defs are serialized as top-level records; classes contribute indirectly through `"!instanceof"`. `translateInit` has special handling for `VarBitInit` only when its base is a `VarInit`; other non-concrete forms collapse to `"kind": "complex"`.
