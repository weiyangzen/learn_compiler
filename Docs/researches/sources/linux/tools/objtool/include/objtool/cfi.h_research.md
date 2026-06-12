# Research: sources/linux/tools/objtool/include/objtool/cfi.h

## Purpose

`cfi.h` defines objtool's architecture-neutral call-frame-information state. It is the shared representation used to track CFA, saved registers, stack size, DRAP state, unwind hint type, and signal/end markers during validation and ORC generation.

## Important APIs and Data Structures

- `CFI_UNDEFINED`, `CFI_CFA`, `CFI_SP_INDIRECT`, and `CFI_BP_INDIRECT` define synthetic CFI bases.
- `struct cfi_reg` stores a base register and offset.
- `struct cfi_init_state` stores initial register and CFA state from the architecture.
- `struct cfi_state` stores hashed full validation state, including `regs`, `vals`, `cfa`, stack size, DRAP fields, unwind type, scratch/frame flags, signal/end flags, and forced-undefined state.

## Control Flow

This header has no executable control flow. `check.c` initializes, hashes, compares, and updates `struct cfi_state` values as it walks instructions and alternatives.

## Dependencies

It includes the selected architecture's `arch/cfi_regs.h` for `CFI_NUM_REGS` and hardware register indexes, plus Linux list/hash node support.

## Integration Points

Architecture decoders emit stack operations using CFI register indexes. `check.c` updates `struct cfi_state` from those operations, stores CFI pointers on instructions, and validates consistency at joins. Architecture ORC code converts `struct cfi_state` into ORC entries. Unwind hints from discard sections populate CFI states directly.

## Risks

The `hash` node must remain first for CFI hash comparisons. Register-array size depends on each architecture header, so mismatched constants can corrupt state. Synthetic bases such as `CFI_SP_INDIRECT` and `CFI_BP_INDIRECT` require coordinated support in validation and ORC output.

## Test and Build Signals

Signals include stable stack-state validation, CFI hash reuse statistics under `--stats`, correct ORC output for supported CFA bases, and clear stack mismatch diagnostics when control-flow paths reach an instruction with incompatible CFI state.
