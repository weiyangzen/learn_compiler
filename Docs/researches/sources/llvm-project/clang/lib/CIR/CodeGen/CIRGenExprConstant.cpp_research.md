# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprConstant.cpp

Source group: `group-004861-267f9ef07ec9`
Grouped report: `Docs/researches/groups/group-004861-267f9ef07ec9_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprConstant.cpp`
- Purpose: emits CIR constant attributes and constant lvalues for initializers and evaluated `APValue`s, including arrays, records, vectors, member pointers, complex constants, null constants, and global-address constants.
- Important symbols:
  - `ConstantAggregateBuilder` incrementally assembles aggregate constants with offset tracking, padding insertion, overwrite support, and final record construction.
  - `ConstRecordBuilder` lowers record/union initializers and `APValue` record states, including bitfields, base subobjects, vptr setup, and zero-init padding.
  - `ConstExprEmitter` is the AST visitor for constant-emittable expressions like init lists, trivial constructors, string literals, and some casts.
  - `ConstantLValueEmitter` handles address constants for globals, functions, RTTI, string literals, temporaries, and flat-offset indexing.
  - `ConstantEmitter` is the public coordinator for initializer emission, abstract vs non-abstract modes, APValue fallback, and memory-form conversion.
  - `emitNullConstant`, `emitNullConstantForBase`, `emitNullConstantAttr` synthesize zero/null layouts for records, pointers, and member pointers.
- Dependencies/configuration: relies on `CIRGenModule`, `CIRGenCXXABI`, `CIRGenRecordLayout`, `APValue`, AST record layout/type APIs, MLIR attributes/types, CIR data layout, and builder helpers for record/array/vector/global-view attrs.
- Integration role: this is the constant-materialization layer used by global/static initialization and any code path that needs a compile-time CIR attribute instead of runtime emission.
- Risks:
  - Many core gaps remain: `split()` is NYI, which limits overlapping aggregate updates and some bitfield/padding rewrites.
  - Array/vector initializer-list handling is incomplete in `ConstExprEmitter`; many cases intentionally fall back or return null.
  - Numerous NYI branches remain for designated updates, Objective-C constructs, block/call lvalues, atomic tail padding, `_BitInt`, virtual-base null constants, and some cast kinds.
  - Constant lvalue support is mostly attribute-based; non-attribute offsetting and non-pointer destinations are not implemented.
- Study notes:
  - Aggregate construction distinguishes “natural layout” from packed layout and can synthesize explicit padding to preserve ABI layout.
  - Record emission supports `[[no_unique_address]]` by allowing later overwrites into tail padding.
  - `ConstantLValueEmitter` computes structured indices from a flat byte offset so a `GlobalViewAttr` can represent subobject addresses without emitting runtime GEP-like code.
  - Function-address constants intentionally use the destination pointer type rather than the function symbol type to stay valid if a declaration is later replaced by a prototyped definition.
