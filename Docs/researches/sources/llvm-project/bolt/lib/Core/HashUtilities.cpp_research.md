# Research: sources/llvm-project/bolt/lib/Core/HashUtilities.cpp

## Purpose

This file computes hash strings for instructions, basic blocks, symbols, expressions, and profiled call-site data. The hashes support stale profile matching by comparing block structure at different strictness levels.

## Important APIs and Data Structures

- `hashInteger` encodes integers into little-endian byte strings with a zero byte for zero.
- `hashSymbol` hashes non-function, non-jump-table symbol values from `BinaryContext`.
- `hashExpr` recursively hashes `MCExpr` trees by kind, opcode/specifier, and subexpressions.
- `hashInstOperand` hashes immediate, register, and expression operands.
- `hashBlock` builds a hash string from instruction opcodes and selected operands through a caller-provided operand hash function.
- `hashBlockLoose` hashes a sorted set of mnemonic names while ignoring operands, nops, pseudos, and unconditional jumps.
- `hashBlockCalls` hashes sorted called-function names for both `BinaryBasicBlock` and YAML profile data.

## Control Flow

The strict block hash walks instructions in block order, skips pseudos and unconditional branches, normalizes x86 conditional branch opcodes to short forms, appends opcode names, and then appends hashes of prime operands. The loose block hash collects normalized mnemonics into a set and concatenates sorted values, making it insensitive to instruction ordering and operands. The call hash collects direct call target names, sorts them, and concatenates the result.

## Dependencies

The file depends on `HashUtilities.h`, `BinaryContext`, `BinaryBasicBlock`, `MCPlus` operand helpers, `MCInstPrinter`, `NameResolver`, LLVM MC expression classes, and YAML BOLT profile types.

## Integration Points

Profile matching and stale-profile import paths can choose between strict operand-aware hashes, loose opcode hashes, and call-target hashes. `BinaryContext` supplies symbol values, function-symbol recognition, jump-table lookup, target architecture, instruction printer, and `MCPlusBuilder` instruction classification.

## Risks

These functions return raw strings intended to be fed to an external hash or comparison layer; embedded NUL bytes are intentional. Ignoring function symbols and jump-table references improves stability but can increase collisions. `hashBlockLoose` uses a `std::set`, so repeated opcodes are collapsed, trading precision for tolerance. `MCExpr::Target` returns an empty string, so target-specific expressions are not distinguished.

## Test and Build Signals

Tests should verify stable hashes for unchanged blocks, tolerance of unconditional branch changes, x86 short/long conditional branch normalization, operand differences in strict mode, collision-prone loose-mode cases, function/jump-table symbol exclusion, and parity between binary and YAML call-name hashing after `NameResolver::dropNumNames`.
