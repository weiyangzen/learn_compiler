# Research: sources/linux/arch/riscv/kernel/vector.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/vector.c`. Author: Andy Chiu <andy.chiu@sifive.com> There are 32 vector registers with vlenb length. If the thead,vlenb property was provided by the firmware, use that instead of probing the CSRs.

## Important APIs/Data Structures
Top-level routines include `riscv_v_setup_vsize`, `riscv_v_setup_ctx_cache`, `insn_is_vector`, `riscv_v_thread_ctx_alloc`, `riscv_v_thread_alloc`, `riscv_v_thread_free`, `riscv_v_ctrl_get_cur`, `riscv_v_ctrl_get_next`. Important type declarations include `struct __riscv_v_ext_state *ctx)`. Exported symbols include `riscv_v_vsize`, `riscv_v_vstate_ctrl_user_allowed`.

## Control Flow
Top-level flow is organized around `riscv_v_setup_vsize`, `riscv_v_setup_ctx_cache`, `insn_is_vector`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. User-context paths validate and stage data before writing back into live task or register state. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/export.h>`, `<linux/sched/signal.h>`, `<linux/types.h>`, `<linux/slab.h>`, `<linux/sched.h>`, `<linux/uaccess.h>`, `<linux/prctl.h>`, `<asm/thread_info.h>`, `<asm/processor.h>`, `<asm/insn.h>`, ....

## Integration Points
Exports symbols for wider kernel use: `riscv_v_vsize`, `riscv_v_vstate_ctrl_user_allowed`. Registration or externally visible hooks include `if (!register_sysctl("abi", riscv_v_default_vstate_table))`; `core_initcall(riscv_v_init);`. Within the allowed subset, `riscv_v_setup_vsize` is referenced by `smpboot.c`; `riscv_v_setup_ctx_cache` is referenced by `process.c`; `insn_is_vector` is referenced by `traps_misaligned.c`; `riscv_v_thread_alloc` is referenced by `process.c`.

## Risks
User memory marshaling is a key risk area; layout drift or partial-copy handling bugs can corrupt architectural state or return the wrong fault mode. The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
Runtime exposure is visible through hooks such as `core_initcall(riscv_v_init);`.
