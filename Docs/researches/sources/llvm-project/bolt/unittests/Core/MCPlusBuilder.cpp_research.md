# Research: sources/llvm-project/bolt/unittests/Core/MCPlusBuilder.cpp

## Purpose
This large gtest file validates architecture-specific `MCPlusBuilder` helpers for register aliases, instruction synthesis, branch manipulation, BTI/pointer-auth recognition, register access analysis, and annotations.

## Important APIs/data structures
The parameterized fixture `MCPlusBuilderTester` creates an in-memory ELF `ObjectFile`, initializes `BinaryContext`, and installs an `MCPlusBuilder`. Tests use `MCInstBuilder`, `BinaryFunction`, `BinaryBasicBlock`, `BitVector`, AArch64 and X86 opcode/register enums, `BTIKind`, and `MCPlus::MCLandingPad`.

## Control flow
Architecture-specific tests skip unless the current parameter matches. AArch64 tests inspect immediate materialization sequences, reversible compare-and-branch transforms, `createCmpJE/JNE`, BTI insertion/coverage, accessed register masks, pointer-auth classification, and zeroing idioms. X86 tests check aliases, register-to-immediate replacement, and compare/jump synthesis. A common annotation test verifies EH annotation encoding and death on out-of-range values.

## Dependencies
It depends on target-specific generated headers, LLVM MC/DWARF/object support, BOLT core/rewrite setup, and gtest including death-test support.

## Integration points
The file directly exercises helper APIs used by many BOLT passes when rewriting machine instructions.

## Risks
Tests are tightly coupled to target opcode encodings, operand order, and alias sets. Some behavior depends on configured targets and compile definitions.

## Test/build signals
Passing tests show exact opcodes, operands, register masks, target symbols, and expected assertions for invalid annotation values.
