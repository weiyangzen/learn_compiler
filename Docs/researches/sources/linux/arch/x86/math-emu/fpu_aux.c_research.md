# Research: sources/linux/arch/x86/math-emu/fpu_aux.c

## Purpose
Implements miscellaneous x87 auxiliary instructions and soft-state initialization for the software emulator.

## Important APIs/Data Structures
Important functions include `fpstate_init_soft()`, `finit()`, `finit_()`, `fstsw_()`, `fp_nop()`, `fld_i_()`, `fxch_i()`, the conditional move family `fcmov*()`, `ffree_()`, `ffreep()`, `fst_i_()`, and `fstp_i()`. Small dispatch tables such as `finit_table`, `fstsw_table`, and `fp_nop_table` map `FPU_rm` to the specific suboperation.

## Control Flow
Initialization clears the software state and seeds default control/tag words. Instruction handlers then either manipulate stack tags/state directly, or perform guard checks for empty stack entries and masked-invalid behavior before copying/exchanging registers or conditionally moving values based on `EFLAGS`.

## Dependencies
Depends on emulator globals from `fpu_system.h`/`fpu_emu.h`, status/control-word helpers, and stack/tag helpers like `FPU_settagi()`, `FPU_copy_to_regi()`, and `FPU_pop()`.

## Integration Points
The file is referenced by `fpu_entry.c` dispatch tables and also supplies the externally visible `fpstate_init_soft()` initialization routine used to seed software FPU state in task structures.

## Risks
Many handlers need to mimic exact x87 masked-invalid corner cases, especially `fld st(i)`, `fxch`, and `fcmov*`. Stack-tag corruption here would poison later instructions in ways that are hard to attribute back to the source.

## Test/Build Signals
No tests are embedded. Signals include its presence in the emulator object list and its broad prototype exposure through `fpu_proto.h`.
