# Research: sources/linux/arch/arm/mm/abort-macro.S

## Purpose
This file provides shared abort-decoding macros used by several early-abort backends. Its job is to centralize the instruction-pattern quirks that make certain load instructions look like writes.

## Important APIs/Data Structures
The two important macros are `do_thumb_abort` and `teq_ldrd`. `do_thumb_abort` identifies Thumb `LDRSB` and normalizes the FSR write bit before tail-calling `do_DataAbort`; `teq_ldrd` matches the ARM `LDRD` encoding so callers can suppress false store classification.

## Control Flow
`do_thumb_abort` checks `PSR_T_BIT`, reads the 16-bit Thumb opcode, masks it to the opcode field, identifies `LDRSB`, and uses bit 11 as the normalized load/store indicator. `teq_ldrd` constructs a mask, extracts the relevant opcode fields, and compares them against the `LDRD` pattern without branching on its own.

## Dependencies
It depends on the register naming conventions used by the callers, on `uaccess_disable`, on mode bits such as `PSR_T_BIT`, and on the existence of `do_DataAbort` at the tail-call site.

## Integration Points
`abort-ev4t.S`, `abort-ev5t.S`, `abort-ev5tj.S`, and `abort-ev6.S` all include this file. It is not built directly; it exists to keep those handlers consistent.

## Risks
A bug here would affect multiple abort families at once. The macros also encode subtle architectural assumptions about Thumb `LDRSB` and ARM `LDRD`, so drift from the actual instruction semantics would be hard to notice until fault handling changes.

## Test/Build Signals
The build signal is indirect: any backend including this file must still assemble cleanly. Runtime signals are consistent false-write correction across all abort handlers that include it.
