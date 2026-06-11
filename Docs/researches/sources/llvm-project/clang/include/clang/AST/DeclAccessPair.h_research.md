# Research: sources/llvm-project/clang/include/clang/AST/DeclAccessPair.h

Source group: `group-004765-8797ce1f4411`
Grouped report: `Docs/researches/groups/group-004765-8797ce1f4411_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclAccessPair.h`
- **Purpose:** Defines `DeclAccessPair`, a compact POD used to store a `NamedDecl*` together with its `AccessSpecifier`, or lazily a declaration ID plus access. It is designed for tight storage and union compatibility.
- **Important symbols / layout:**
  - `DeclAccessPair::make` stores an in-memory `NamedDecl*` plus access.
  - `DeclAccessPair::makeLazy` stores a serialized decl ID plus access.
  - `getDecl`, `getDeclID`, `getAccess`, `setDecl`, `setAccess`, `set`.
  - Internal layout uses a 64-bit packed integer:
    - low 2 bits: `AccessSpecifier`
    - 3rd bit: discriminant for decl-ID vs pointer
    - upper bits: pointer or shifted ID
- **Dependencies:** Uses `clang/Basic/Specifiers.h` for `AccessSpecifier` and LLVM endian-aware packed integral support. Forward-declares `NamedDecl`.
- **Integration role:** This is a low-level container used where AST nodes need to carry access-qualified declarations efficiently; in the provided `Decl.h` it is immediately consumed by `FunctionDecl::DefaultedOrDeletedFunctionInfo` to cache lookup results for defaulted function definitions.
- **Risks / sharp edges:**
  - Correctness depends on pointer alignment and available low bits; the file enforces this with `static_assert(alignof(DeclAccessPair) == alignof(void *))`.
  - `getDecl()` and `getDeclID()` assert on the active representation; callers must know whether they are dealing with deserialized/lazy state.
  - Raw bit-packing and `reinterpret_cast<uint64_t>` make this storage format inherently ABI- and layout-sensitive.
- **Study notes:** This header is small but important because it explains how access-qualified declaration references are stored without an extra word. When tracing AST serialization or defaulted/deleted function machinery, remember that this type may hold unresolved decl IDs rather than live pointers.
