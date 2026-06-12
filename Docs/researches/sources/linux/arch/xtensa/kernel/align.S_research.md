# Research: sources/linux/arch/xtensa/kernel/align.S

## Purpose
- Implements fast handlers for Xtensa unaligned and load/store exceptions, emulating the faulting memory operation when the architecture or configuration allows recovery.

## Important APIs/Data Structures
- Exported handlers `fast_load_store`, `fast_unaligned`, and `fast_unaligned_fixup`.
- Internal decode tables `.Lload_table` and `.Lstore_table`, plus `.Lsave_and_load_instruction` for instruction fetch/decode setup.

## Control Flow
- `fast_load_store` and `fast_unaligned` fetch the faulting instruction, decode opcode fields, reconstruct the aligned data value or store mask, and patch the saved register frame or memory image accordingly.
- The code handles narrow and full-width loads/stores, endian-sensitive halfword extraction, MMU user-access checks, loop-end adjustment, and single-step `icount` maintenance before returning with `rfe`.
- If decode or access constraints fail, `.Linvalid_instruction` restores enough state to tail into the normal user or kernel exception path; `fast_unaligned_fixup` repairs nested-fault state and re-dispatches using the exception table.

## Dependencies
- Depends on many assembly offsets from `asm-offsets.h`, MMU access helpers from `asm-uaccess.h`, and trap-dispatch state from `exc_table`.

## Integration Points
- Registered as fast trap handlers from `traps.h` and invoked by low-level exception vectors in `entry.S`.
- Touches the saved `pt_regs` image directly and therefore depends on the exact stack-frame format from `asm/ptrace.h`.

## Risks
- This is delicate emulation code in exception context; opcode-decode mistakes can corrupt user registers or memory while appearing to recover the fault.
- The fixup path is explicitly designed for double-exception survival, which makes changes to save/restore ordering especially risky.

## Test/Build Signals
- Build signal is successful assembly across endian and config variants.
- Runtime signals are recoverable unaligned accesses where supported, correct fault fallback where not supported, and no nested-fault crashes during emulation.
