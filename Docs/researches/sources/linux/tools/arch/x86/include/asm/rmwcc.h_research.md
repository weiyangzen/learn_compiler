# Research: sources/linux/tools/arch/x86/include/asm/rmwcc.h

## Purpose
`rmwcc.h` provides macros for generating read-modify-write operations that return a condition-code result using `asm goto`.

## Important APIs/Data Structures
- `__GEN_RMWcc(fullop, var, cc, ...)` emits an operation and conditional jump, returning `1` if the condition is true and `0` otherwise.
- `GEN_UNARY_RMWcc()` wraps unary operations.
- `GEN_BINARY_RMWcc()` wraps binary operations with a value constraint and operand.

## Control Flow
The generated code executes inline assembly containing the requested operation followed by `j<cc>` to an `asm goto` label. C control flow returns `0` on fallthrough and `1` at the label.

## Dependencies
- Requires compiler support for `asm goto`.
- Assumes x86 condition-code suffix syntax and memory operands.
- Uses a `"memory"` clobber to constrain compiler reordering around the generated operation.

## Integration Points
- Can be used by atomic or bit-operation helpers that need both to modify memory and report a flags result.
- The macro layer hides repetitive `asm goto` boilerplate from callers.
- Tool-side headers can compile kernel-like low-level helpers using these macros.

## Risks
- Incorrect operand constraints from callers can miscompile the assembly.
- Condition-code names must match x86 jump suffixes.
- Because the macro returns directly, it is only valid inside functions with compatible return type semantics.

## Test/Build Signals
- Compile tests must use a compiler that supports `asm goto`.
- Runtime tests should exercise true and false condition-code paths for unary and binary operations.
- Assembly inspection can confirm only one RMW operation is emitted.
