# Research: sources/llvm-project/bolt/test/X86/Inputs/jmp_opt3.cpp

## Purpose
This C++ input defines the middle function in a small call chain for jump optimization tests.

## Important APIs/Data Structures
The file declares `int f()` and defines `int g()`. No persistent data structures are present.

## Control Flow
`g` calls `f` and returns its result directly, making it a natural candidate for tail-call or jump forwarding optimization.

## Dependencies
The source depends on a separate definition of `f`, supplied by `jmp_opt2.cpp` in this input set.

## Integration Points
Together with `jmp_opt.cpp`, this file creates a `main -> g -> f` call chain. BOLT can test whether it recognizes and optimizes a function that simply delegates to another function.

## Risks
Compiler optimization may convert the call to a tail jump before BOLT sees it, or eliminate `g` under whole-program optimization. The test must keep the intended code shape stable.

## Test/Build Signals
Build success requires resolving `f`. A stable test binary should expose a callable `g` whose only semantic effect is forwarding `f`'s return value.
