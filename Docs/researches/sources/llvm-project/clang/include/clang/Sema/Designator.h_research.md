# Research: sources/llvm-project/clang/include/clang/Sema/Designator.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Designator.h`
- Purpose: parsed representation of C99/GNU designated initializer selectors before semantic lowering.
- Important symbols: `Designator` is a small discriminated union over field, array index, and GNU array-range designators. `Designation` is just a `SmallVector<Designator, 2>` sequence builder.
- Dependencies/configuration: minimal dependencies on `Expr`, `IdentifierInfo`, and `SourceLocation`. GNU extension support is explicit in `ArrayRangeDesignator`.
- Integration role: parser records initializer path components like `.field`, `[idx]`, `[a ... b]`; later semantic initialization code consumes the ordered `Designation`.
- Risks: `RBracketLoc` is `mutable` and set after construction, so parse order matters. The class uses placement-new into a union but has no explicit destructor because payloads are trivial; changing payload types would require care.
- Study notes: this is intentionally lightweight; the semantics of validity, field lookup, or bounds are deferred elsewhere.
