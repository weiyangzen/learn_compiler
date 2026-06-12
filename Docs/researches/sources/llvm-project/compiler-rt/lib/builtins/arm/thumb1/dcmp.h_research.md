# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/thumb1/dcmp.h

## Purpose
Provides the shared Thumb-1 double-precision floating-point comparison skeleton included from comparison assembly files.

## Important APIs/Data Structures
It is not a standalone exported function. The including file must define operand register aliases, a return macro, and `LOCAL_LABEL(NaN)`. Local labels used here include `NaN`, `NaNInf_check_negative`, `NaNInf_check_positive`, `NaN_check_positive`, `equal`, `low_word_negative`, `low_word_positive`, `negative`.

## Control Flow
The skeleton first ORs operand sign/exponent bits to split positive and negative paths. Fast paths compare integer encodings when NaNs are ruled out; slower paths distinguish infinities from NaNs, handle signed zero equality, reverse comparisons for negative encodings, and branch to the includer-supplied NaN result.

## Dependencies
This header depends on register aliases and macros supplied by the including listed assembly file plus assembler helpers from that file's include chain.

## Integration Points
It centralizes IEEE compare ordering logic for soft-float compare entry points so `cmp`, `ge`, `le`, `eq`, `ne`, and unordered helpers can vary only result construction.

## Risks
Risks are subtle condition-code contracts: callers expect LO/EQ/HI to represent numeric ordering, NaNs to dispatch to the includer, and signed zeros to compare equal. Thumb-1 variants also have tighter scratch-register and instruction-encoding constraints.

## Test/Build Signals
Build signals are successful inclusion from every listed compare wrapper. Runtime signals are exhaustive or targeted comparisons around negative values, plus/minus zero, infinities, quiet/signaling NaNs, and operands whose ORed exponent bits mimic all-ones without either operand being NaN.

## Source Notes
This report is based on the listed file only. The file has 232 source lines. Exported or macro-level symbols detected here: none declared in this file. Includes detected here: none declared in this file.
