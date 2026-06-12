# Research: sources/linux/arch/nios2/kernel/misaligned.c

## Purpose
This translation unit implements misaligned memory access emulation and fixup logic for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `get_reg_val`, `put_reg_val`, `handle_unaligned_c`, `misaligned_calc_reg_offsets`, `misaligned_init`.
- Static tables or dispatch arrays such as `sys_stack_frame_reg_offset` shape lookup or exception-routing behavior.
- Important macros and constants include `INST_LDHU`, `INST_STH`, `INST_LDH`, `INST_STW`, `INST_LDW`, `UM_WARN`.
- The file is built around dependencies from `<linux/errno.h>`, `<linux/string.h>`, `<linux/proc_fs.h>`, `<linux/init.h>`, `<linux/sched.h>`, `<linux/uaccess.h>`.

## Control Flow
- The source is organized around `get_reg_val`, `put_reg_val`, `handle_unaligned_c`, `misaligned_calc_reg_offsets`, `misaligned_init`, which appear in the order callers or boot paths consume them.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.

## Dependencies
- Direct include dependencies are `<linux/errno.h>`, `<linux/string.h>`, `<linux/proc_fs.h>`, `<linux/init.h>`, `<linux/sched.h>`, `<linux/uaccess.h>`, `<linux/seq_file.h>`, `<asm/traps.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `get_reg_val`, `put_reg_val`, `handle_unaligned_c`, `misaligned_calc_reg_offsets`, `misaligned_init` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
