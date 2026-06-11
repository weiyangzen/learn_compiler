# Research: sources/llvm-project/clang/lib/Serialization/ASTCommon.cpp

Source group: `group-004985-3a63c5ede6f5`
Grouped report: `Docs/researches/groups/group-004985-3a63c5ede6f5_research.md`

## `sources/llvm-project/clang/lib/Serialization/ASTCommon.cpp`
Purpose: shared serialization-side utilities used by both AST reader and writer: builtin-type indexing, selector hashing, definitive-decl-context lookup, redeclarability classification, and anonymous-decl numbering policy.

Important symbols/configuration:
- `ASTDeserializationListener::~ASTDeserializationListener()`: out-of-line dtor to anchor vtable.
- `serialization::TypeIdxFromBuiltin(const BuiltinType *)`: maps every `BuiltinType::Kind` to a serialized predefined type ID, including macro-generated OpenCL/AArch64/PPC/RISCV/Wasm/AMDGPU/HLSL cases.
- `serialization::ComputeHash(Selector)`: DJB hash across selector slots; zero-arg selectors still hash one slot path.
- `serialization::getDefinitiveDeclContext(const DeclContext *)`: returns the single authoritative decl context when one exists, otherwise `nullptr`.
- `serialization::isRedeclarableDeclKind(unsigned)`: exhaustive switch over `Decl::Kind`.
- `serialization::needsAnonymousDeclarationNumber(const NamedDecl *)`: decides when serialization must assign stable numeric identities to otherwise non-name-matchable declarations.

Dependencies:
- Pulls in C++ and ObjC decl headers, identifier hashing support, deserialization listener, and `llvm::djbHash`.
- Macro includes from Clang builtin-type definition tables are part of the ABI-ish serialization mapping surface.

Integration role:
- Centralizes logic that must stay reader/writer consistent; mismatches here would corrupt AST file interoperability.
- `TypeIdxFromBuiltin` is especially serialization-format-sensitive because predefined IDs are persistent encoding choices.

Risks:
- Exhaustive switches are maintenance hot spots: adding new `BuiltinType::Kind` or `Decl::Kind` requires updating this file or risking missing serialization support / `llvm_unreachable`.
- `getDefinitiveDeclContext` intentionally returns `nullptr` for several multi-definition or awkward cases; callers must handle fallback paths.
- Anonymous-numbering heuristics depend on lexical context and template/friend/block-scope subtleties; behavior changes can affect module/PCH stability.

Study notes:
- The macro-expanded builtin mappings are worth reviewing against `ASTBitCodes` predefined IDs; this is a compatibility boundary.
- `needsAnonymousDeclarationNumber` captures several serialization identity edge cases: dependent friend decls, static locals, unnamed members, and block-local tags/blocks.
