# Research: sources/llvm-project/bolt/include/bolt/Core/MCInstUtils.h

## Purpose
`MCInstUtils.h` declares utilities for referencing and matching LLVM `MCInst` instructions inside BOLT functions and basic blocks. It supports stable-looking instruction references across CFG and non-CFG representations and provides a lightweight operand-matching DSL for target-specific pattern recognition.

## Important APIs and Data Structures
`MCInstReference` can point either to an instruction inside a `BinaryBasicBlock` by index or to a pre-CFG instruction in a `BinaryFunction` map by iterator. It exposes `get`, `getMCInst`, conversion to `const MCInst &`, `empty`, `hasCFG`, `getFunction`, `getBasicBlock`, `computeAddress`, and `print`.

`LowLevelInstMatcherDSL` contains `OpMatcher<T>`, `Reg`, `Imm`, and templated `matchInst`. Matchers can capture values or match existing captured/literal values while rolling back captures on failed matches.

## Control Flow
Instruction references are built from a block, function iterator, or by locating an `MCInst` inside a function. Access dispatches through a `std::variant` depending on whether CFG is available. Address computation walks instruction layout and may use an `MCCodeEmitter`. Pattern matching first checks opcode, remembers matcher state, evaluates operands left to right, then restores captured values if any operand fails.

## Dependencies
The file depends on `BinaryBasicBlock`, `BinaryFunction`, `MCPlus`, `MCCodeEmitter`, `MCInst`, maps, variants, and target register/immediate types from LLVM MC.

## Integration Points
Target-specific BOLT code can use `MCInstReference` for diagnostics, analyses, and metadata that must work before and after CFG construction. The DSL is used by low-level target recognizers that need exact ordered instruction matching, complementing the tree-oriented matcher interface in `MCPlusBuilder`.

## Risks
`MCInstReference` is invalidated if the containing function or block mutates; the header explicitly warns about this. Block indexing uses pointer arithmetic and assumes basic-block instruction storage is vector-like. Non-CFG equality compares map iterator keys and assumes valid iterators. The matching DSL only matches operand prefixes and does not encode target-specific semantics.

## Test and Build Signals
Signals include target pattern-matching tests, instruction-address diagnostics, and transformations that mutate instruction vectors. Assertions about invalid references or too many operands indicate misuse. Build risks include changes to `BinaryBasicBlock` storage or MC operand/register APIs.
