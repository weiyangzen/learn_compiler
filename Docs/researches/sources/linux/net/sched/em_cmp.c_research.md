# Research: sources/linux/net/sched/em_cmp.c

## Purpose
`em_cmp.c` implements `TCF_EM_CMP`, an extended match that compares an 8-, 16-, or 32-bit value read from packet data against a configured value using equality, less-than, or greater-than.

## Important APIs and Data Structures
- `em_cmp_ops` registers the kind and declares a fixed `datalen` of `sizeof(struct tcf_em_cmp)`.
- `struct tcf_em_cmp` provides base layer, offset, alignment width, mask, operand, comparison value, and optional transform flag.
- `tcf_get_base_ptr()` resolves the configured packet layer and `tcf_valid_offset()` validates bounds.

## Control Flow
The generic ematch core copies the fixed config data because this module has no custom `change()` callback. `em_cmp_match()` resolves the base pointer, adds the offset, checks the requested access width, loads the value as U8/U16/U32, optionally converts big-endian network order to CPU order for U16/U32 when `TCF_EM_CMP_TRANS` is set, applies a mask, then evaluates `EQ`, `LT`, or `GT`.

## Dependencies
This module depends on skb data access helpers, unaligned big-endian readers, `tc_em_cmp` UAPI definitions, and TC ematch core registration.

## Integration Points
It is used inside generic ematch trees attached to classifiers that support extended matches. It delegates all parsing, allocation, dumping, inversion, and boolean evaluation to `ematch.c`.

## Risks
Incorrect layer, offset, or alignment causes a non-match rather than an error at runtime. Endianness is controlled by the transform flag; user space must set it consistently with the value being compared. The module only supports the three operand types and silently returns false for unknown operands.

## Test/Build Signals
Build signal is module alias `TCF_EM_CMP`. Runtime tests should cover U8/U16/U32 reads, offset bounds failures, mask application, transform vs no-transform values, each comparison operand, inversion through the ematch core, and use in AND/OR expression trees.
