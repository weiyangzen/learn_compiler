# Research: sources/linux/arch/riscv/kernel/usercfi.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/usercfi.c`. Deepak Gupta <debug@rivosinc.com>

## Important APIs/Data Structures
Top-level routines include `is_shstk_enabled`, `is_shstk_allocated`, `is_shstk_locked`, `set_shstk_base`, `get_shstk_base`, `set_active_shstk`, `get_active_shstk`, `set_shstk_status`.

## Control Flow
Top-level flow is organized around `is_shstk_enabled`, `is_shstk_allocated`, `is_shstk_locked`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. User-context paths validate and stage data before writing back into live task or register state.

## Dependencies
Primary headers: `<linux/sched.h>`, `<linux/bitops.h>`, `<linux/types.h>`, `<linux/mm.h>`, `<linux/mman.h>`, `<linux/uaccess.h>`, `<linux/sizes.h>`, `<linux/user.h>`, `<linux/syscalls.h>`, `<linux/prctl.h>`, ....

## Integration Points
Registration or externally visible hooks include `SYSCALL_DEFINE3(map_shadow_stack, unsigned long, addr, unsigned long, size, unsigned int, flags)`; `__setup("riscv_nousercfi=", setup_global_riscv_enable);`. Within the allowed subset, `is_shstk_enabled` is referenced by `ptrace.c`, `signal.c`; `is_shstk_locked` is referenced by `ptrace.c`; `set_shstk_base` is referenced by `process.c`.

## Risks
User memory marshaling is a key risk area; layout drift or partial-copy handling bugs can corrupt architectural state or return the wrong fault mode. The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
Runtime exposure is visible through hooks such as `SYSCALL_DEFINE3(map_shadow_stack, unsigned long, addr, unsigned long, size, unsigned int, flags)`.
