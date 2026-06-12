# Research: sources/llvm-project/bolt/test/X86/Inputs/jmp_opt.cpp

## Purpose
This C++ input provides a small caller for jump optimization tests where a return value flows through a simple arithmetic expression.

## Important APIs/Data Structures
The file declares external `int g()` and defines `int main()`. Locals `x` and `y` capture the callee result and its square.

## Control Flow
`main` calls `g()`, multiplies the returned value by itself, and returns the product. There are no explicit branches.

## Dependencies
The source depends on a separately linked definition of `g`, likely supplied by another fixture in the same jump-optimization family. It requires normal C++ compilation and linking.

## Integration Points
This file forms the top-level call into the `g`/`f` chain used by related `jmp_opt2.cpp` and `jmp_opt3.cpp` inputs. BOLT can use the chain to test tail-call or jump simplification while preserving return-value semantics.

## Risks
If `g` is not linked, the test will fail at link time. With compile-time optimization and whole-program visibility, the call and multiplication can be simplified away, reducing coverage of post-link jump optimization.

## Test/Build Signals
Build success requires resolving `g`. Runtime output is represented by the process exit code, which should be the square of the value returned by `g`.
