# Research: sources/llvm-project/bolt/test/runtime/X86/section-reloc-with-addend.s

## Purpose
This assembly test reproduces a relocation bug involving a section symbol plus a large negative addend. It verifies that BOLT sign-extends the negative LEA relocation result correctly.

## Important APIs/data structures
The key structure is `main`, which computes `mystring - 0x1000000` with `leaq`, then compensates with `addq $0x1000000`. The data object `mystring` is mutable `.data`.

## Control flow
When enough arguments are present, `main` computes the adjusted string address, changes the leading character by adding two, prints the string, and returns zero.

## Dependencies
It uses `llvm-mc`, `llvm-strip`, `%clang`, `llvm-bolt`, `FileCheck`, and libc `puts`.

## Integration points
The test exercises finalized instruction printing and runtime relocation correctness for section-relative expressions with negative addends.

## Risks
Without sign extension, the LEA immediate can encode the wrong address, causing memory corruption or a crash. Stripping BB symbols is part of preventing unintended entry-point classification.

## Test/build signals
`FileCheck` verifies BOLT prints an LEA with a subtraction-like expression, and runtime output must match the modified string pattern.
