# Research: sources/linux/arch/arm64/include/asm/debug-monitors.h

## Purpose
Defines arm64 debug-event encodings and the software interface for single-step, BRK, hardware-breakpoint, and AArch32 breakpoint handling.

## Important APIs/Data Structures
- Structs: `task_struct`.
- Enums: `dbg_active_el`.
- Functions and entry points: `try_step_suspended_breakpoints`, `debug_monitors_arch`, `enable_debug_monitors`, `disable_debug_monitors`, `user_rewind_single_step`, `user_fastforward_single_step`, `user_regs_reset_single_step`, `kernel_enable_single_step`, ....
- Important macros/constants: `__ASM_DEBUG_MONITORS_H`, `DBG_SPSR_SS`, `DBG_ESR_EVT`, `DBG_ESR_EVT_HWBP`, `DBG_ESR_EVT_HWSS`, `DBG_ESR_EVT_HWWP`, `DBG_ESR_EVT_BRK`, `BREAK_INSTR_SIZE`, `AARCH64_BREAK_KGDB_DYN_DBG`, `CACHE_FLUSH_IS_SAFE`, ....

## Control Flow
The header itself is declarative, but it sketches the debug flow: identify the ESR event class, dispatch to single-step or breakpoint helpers, and optionally retry with suspended breakpoints when hardware support is enabled.

## Dependencies
- Direct header dependencies: `<linux/errno.h>`, `<linux/types.h>`, `<asm/brk-imm.h>`, `<asm/esr.h>`, `<asm/insn.h>`, `<asm/ptrace.h>`.
- Configuration gates visible in this file: `CONFIG_HAVE_HW_BREAKPOINT`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Bridges exception decoding, kprobes/uprobes, kgdb, ptrace stepping, and hardware breakpoint support.

## Risks
Trap misclassification here would redirect exceptions to the wrong debug consumer, which is difficult to reason about once multiple facilities are active.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_HAVE_HW_BREAKPOINT`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
