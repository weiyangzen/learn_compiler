# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprAggregate.cpp

Source group: `group-004860-55f298d003b8`
Grouped report: `Docs/researches/groups/group-004860-55f298d003b8_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprAggregate.cpp`
- Purpose: aggregate-expression lowering companion to `CIRGenExpr.cpp`; it emits CIR for arrays, records, initializer lists, aggregate assignments/copies, lambdas, aggregate calls, and null/default initialization into an `AggValueSlot`.
- Core structure: `AggExprEmitter` is a `StmtVisitor` over aggregate-producing AST nodes. It owns `cgf` plus destination slot state and centralizes aggregate load/copy/initialization policy.
- Important symbols: `AggExprEmitter::emitAggLoadOfLValue`, `emitArrayInit`, `emitInitializationToLValue`, `emitNullInitializationToLValue`, `emitFinalDestCopy`, `emitCopy`, `VisitInitListExpr`, `VisitCXXConstructExpr`, `VisitLambdaExpr`, `VisitAbstractConditionalOperator`, `CIRGenFunction::emitAggExpr`, `emitAggregateCopy`, `emitAggExprToLValue`.
- Dependencies: relies on `CIRGenFunction` for lvalue/rvalue emission, constructors, calls, cleanups, and type/layout queries; uses AST record/array metadata, `ConstantEmitter`, and CIR builder ops like `PtrStrideOp`, `Copy`, `DoWhile`, `MemCpy`, comparisons, and field-address helpers.
- Destination model: `AggValueSlot` carries aliasing, overlap, destruction, zeroed-memory, and volatility-related intent. Many decisions are “emit directly into destination if possible, otherwise ensure a temp slot and copy”.
- Array initialization is a key implementation area. `emitArrayInit` handles explicit elements, optional filler, element pointer stepping, alignment propagation, VLA loop-scope indexing for `ArrayInitLoopExpr`, and exception cleanup tracking via `endOfInit`.
- Record initialization: `visitCXXParenListOrInitListExpr` handles bases, unions, ordinary fields, flexible-array stopping, null/default fill, and deferred destruction of initialized subobjects. `getOverlapForBaseInit` and `getOverlapForFieldInit` encode tail-padding overlap rules for bases and `[[no_unique_address]]` fields.
- Aggregate copy semantics: `emitAggregateCopy` lowers trivial aggregate copies to `builder.createCopy`, selecting full-size vs data-size copy depending on overlap so tail padding is not clobbered when it may contain another object.
- Risks: many visitor cases are still NYI, including substantial ObjC/coroutine/template/pseudo-object/volatile/alias/destruction paths. Aggregate support is broad but not complete, and control-flow-heavy or exotic AST forms may fail intentionally.
- Risks: correctness depends on subtle slot flags (`MayOverlap`, zeroed, destructed, aliased) and on cleanup emission around partially initialized arrays/records. Regressions here are likely to show up as double-destruction, missed destruction, or tail-padding corruption.
- Study notes: read this file together with `AggValueSlot` and `CIRGenFunction::emitAggregateCopy`. The main mental model is “visitor chooses destination strategy, then recursively initializes field/element lvalues”. The overlap helpers are especially important for understanding how CIR preserves C++ object-layout rules.
