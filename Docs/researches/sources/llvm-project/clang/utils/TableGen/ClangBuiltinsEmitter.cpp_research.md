# Research: sources/llvm-project/clang/utils/TableGen/ClangBuiltinsEmitter.cpp

Source group: `group-006133-8579e23628b2`
Grouped report: `Docs/researches/groups/group-006133-8579e23628b2_research.md`

## `sources/llvm-project/clang/utils/TableGen/ClangBuiltinsEmitter.cpp`
- Purpose: emits Clang builtin tables and builtin documentation. It converts TableGen builtin records into enumerators, compact `Builtin::Info` tables, X-macro expansions, and reStructuredText docs.
- Important symbols:
  - `BuiltinType` distinguishes normal, atomic, library, language, target, and target-library builtins.
  - `Builtin` struct owns emission for enumerators, `Builtin::Info`, and X-macros.
  - `PrototypeParser` converts textual builtin prototypes into Clang builtin type encoding strings; it handles qualifiers, pointers/references, vectors, address spaces, template substitution `T`, and many hardcoded primitive spellings.
  - `renderAttributes()` serializes attribute records into builtin attribute mangling strings.
  - `collectBuiltins()` expands spellings, template substitutions/affixes, and builtin-prefixed aliases.
  - Documentation side: `BuiltinDocData`, `splitParams()`, `writeBuiltinDocumentation()`.
- Dependencies/configuration: depends on `.td` fields like `Prototype`, `Spellings`, `Attributes`, `Features`, `Header`, `Languages`, `RequiredNamePrefix`, `AddBuiltinPrefixedAlias`, `Template` substitution lists, and documentation records/categories.
- Integration role: central source for generated builtin registry data used by parser/sema/header gating, plus published builtin docs. The encoded prototype strings are ABI/tooling-relevant because Clang builtin handling keys off them.
- Risks:
  - `PrototypeParser` is complex and string-driven; unsupported syntax or subtle grammar mistakes produce hard failures or wrong encodings.
  - Several type mappings and attribute encodings are hardcoded here rather than schema-derived.
  - Output ordering matters: atomics first, prefixed builtins last, which downstream code may rely on.
  - Header-name canonicalization is intentionally restrictive and will reject unexpected header spelling characters.
- Study notes:
  - Separate three concerns: prototype encoding, builtin collection/expansion, and final emission blocks.
  - When debugging a builtin, inspect both `Type` encoding and `Attributes`; many behavior flags are packed into those strings.
  - The docs emitter reconstructs a human-readable prototype independently from the encoded type path.
