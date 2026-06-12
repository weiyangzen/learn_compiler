# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/Inputs/debug-types-expressions.cpp

## Purpose
This C++ fixture supplies overlapping type names and inheritance for DWARF type-expression tests.

## Important APIs/Data Structures
The file defines global `struct A` with `i`, virtual destructor, and method `f`; `struct B : public A` with `j`; and namespace `ns::A` with its own `i`, constructor, and `getA` returning the global `::A`.

## Control Flow
`main` creates a `B` via `new B`, passes it as an `A *` to `foo`, and `foo` calls the virtual-capable `A::f`. Namespace `ns::A::getA` constructs a global `A` and copies a derived value from its namespace-local field.

## Dependencies
It depends on C++ debug info, namespace qualification, inheritance, and method emission. Virtual destructor metadata helps make type relationships more realistic.

## Integration Points
It integrates with tests that evaluate expressions involving debug types, namespace disambiguation, base-class lookup, and return types reconstructed from DWARF.

## Risks
Optimizations or dead-code elimination can drop `ns::A` members if tests do not force their emission. The same type name in different scopes requires correct compiler-context handling.

## Test and Build Signals
Successful use means LLDB can distinguish `::A` from `ns::A`, resolve inherited members on `B`, and evaluate methods or expressions using these types.
