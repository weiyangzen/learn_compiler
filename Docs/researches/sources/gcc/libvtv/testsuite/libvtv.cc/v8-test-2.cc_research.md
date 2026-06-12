# Research: sources/gcc/libvtv/testsuite/libvtv.cc/v8-test-2.cc

## Purpose
This testcase models a V8-like AST hierarchy that uses tag queries plus `reinterpret_cast`-based downcasts guarded by virtual `node_type()` dispatch. It checks that VTV tolerates this common compiler/frontend object pattern.

## Important APIs/Data Structures
- Key types are `AstNode`, `Expression`, `Literal`, and `CallRuntime`.
- Important APIs are `node_type()`, `IsLiteral/IsCallRuntime`, `AsLiteral/AsCallRuntime`, `ExpressionCheck`, and `GetExpression`.

## Control Flow
`ExpressionCheck` creates either a `CallRuntime` or `Literal` depending on the boolean flag. `GetExpression` then dispatches virtually through `node_type()` to decide whether to return a new `Literal` or reuse the original object. `main` simply triggers that flow.

## Dependencies
It depends on `std::string`, virtual dispatch, and compiler-generated VTV checks on the `node_type()` calls.

## Integration Points
The testcase represents a real-world pattern where dynamic type queries are implemented with an explicit tag virtual rather than RTTI.

## Risks
- The program leaks whichever expression objects are created, which is fine for a dispatch regression test but means lifetime is not part of the contract.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
