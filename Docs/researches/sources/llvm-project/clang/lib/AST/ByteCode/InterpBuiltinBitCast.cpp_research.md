# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpBuiltinBitCast.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpBuiltinBitCast.cpp`
Implements constexpr-side `__builtin_bit_cast` and related byte-copy operations for the bytecode interpreter. The core pattern is “walk interpreter objects into a `BitcastBuffer`, then reconstruct the destination”, because runtime objects are richer than raw POD bytes.

Important symbols are `enumerateData`/`enumeratePointerFields` for recursive traversal, `CheckBitcastType` for constexpr eligibility checks, `readPointerToBuffer`, `DoBitCast`, `DoBitCastPtr`, and `DoMemcpy`. It depends on `Pointer`, `Record`, `BitcastBuffer`, `PrimType` dispatch macros, `ASTRecordLayout`, and target endianness from `ASTContext`/`TargetInfo`.

Integration role: this is the interpreter’s object-representation bridge for bit-casts, including bitfields, packed `bool` vectors, floating-point padding, and base/field recursion. Risks/study notes: `CheckBitcastType` is explicitly duplicated from `ExprConstant.cpp` and can drift; the `ReturnOnUninit` parameter is visible but unused here; per-field heap allocation and manual endianness/partial-bit handling are complexity hotspots.
