# Research: sources/llvm-project/bolt/include/bolt/Core/HashUtilities.h

## Purpose
`HashUtilities.h` declares hashing helpers for BOLT binary functions and basic blocks. These hashes are used to identify or compare instruction streams, operands, symbols, expressions, and profile blocks in ways suitable for profile matching and block-level analysis.

## Important APIs and Data Structures
The file declares `hashInteger`, `hashSymbol`, `hashExpr`, `hashInstOperand`, `hashBlock`, `hashBlockLoose`, and `hashBlockCalls`. `OperandHashFuncTy` lets callers customize operand hashing for `hashBlock`. One overload of `hashBlockCalls` operates on YAML profile data through a function-ID-to-profile map and a `BinaryBasicBlockProfile`.

## Control Flow
Hashing proceeds from primitive values and symbols up through operands and full basic blocks. The customizable operand hash function allows stricter or looser matching depending on whether exact operands, call targets, or profile-call structure should dominate the hash.

## Dependencies
The header depends on BOLT `BinaryBasicBlock`, `BinaryContext`, and `ProfileYAMLMapping`. It uses LLVM `DenseMap`, `function_ref`, MC operands/expressions/symbols through included BOLT headers, and standard strings.

## Integration Points
The declarations support profile matching, YAML profile import/export, block identity checks, and transformations that need stable fingerprints across binary versions. Loose and call-focused hash variants are integration points for profile inference when exact instruction identity is too strict.

## Risks
Hash stability is essential: changing the textual representation or included operands can invalidate profile matching across versions. Symbol and expression hashing depends on `BinaryContext`, so different symbolization policies can alter results. Loose hashes may collide more often and need careful downstream validation.

## Test and Build Signals
Signals include profile matching tests, YAML profile round-trip tests, and any tests that compare block hashes. Build failures would usually follow changes to profile YAML structures, MC operand APIs, or `BinaryBasicBlock` interfaces.
