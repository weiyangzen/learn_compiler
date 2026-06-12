# Research: sources/llvm-project/flang/lib/Semantics/check-allocate.h

## Purpose
`check-allocate.h` declares the semantic checker for `ALLOCATE` statements and a small allocation-alias helper.

## Important APIs/data structures
The main class is `AllocateChecker : public virtual BaseChecker`, constructed with `SemanticsContext &` and exposing `void Leave(const parser::AllocateStmt &)`. The header also declares `bool AreSameAllocation(const SomeExpr *root, const SomeExpr *path)`.

## Control flow
The header itself has no implementation. Its `Leave` callback indicates that allocation validation runs after the traversal has visited the `AllocateStmt` children, when typed expressions and symbols should already be available.

## Dependencies
It includes `flang/Semantics/semantics.h` and forward-declares `parser::AllocateStmt`. `SomeExpr` is available through semantic headers included by `semantics.h`.

## Integration points
The semantic checker set uses this class to validate allocation statements. Other semantic code can call `AreSameAllocation` to compare allocation-related expressions using the implementation's current equality rule.

## Risks
The narrow public API hides significant statement-level and object-level state in the `.cpp`; new allocation grammar options require implementation updates without header changes unless new callbacks are needed. `AreSameAllocation` is intentionally simple and may be insufficient for alias-heavy cases.

## Test/build signals
Compilation catches parser type drift. Behavioral tests are those for `check-allocate.cpp`.
