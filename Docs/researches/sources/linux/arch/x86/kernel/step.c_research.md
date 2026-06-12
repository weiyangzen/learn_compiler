# Research: sources/linux/arch/x86/kernel/step.c

## Purpose
Provides x86 single-step and block-step support used by ptrace and debugger-related task control. It keeps software thread flags synchronized with hardware trap-flag and debug-control state.

## Important APIs and Data Structures
- `user_enable_single_step()`, `user_enable_block_step()`, and `user_disable_single_step()` are the externally used helpers.
- `enable_single_step()` handles trap-flag bookkeeping.
- `set_task_blockstep()` toggles `DEBUGCTLMSR_BTF` and `TIF_BLOCKSTEP`.
- `convert_ip_to_linear()` and `is_setting_trap_flag()` inspect user instructions safely.

## Control Flow
When enabling stepping, the code forces `TIF_SINGLESTEP`, marks syscall-exit trapping, sets TF in the saved regs, and checks whether the upcoming user instruction modifies TF itself (for example `popf` or `iret`). If so, it avoids claiming ownership of TF. If block stepping was requested and software owns the step state, it sets `DEBUGCTLMSR_BTF`. Disabling clears block-step first, always clears `TIF_SINGLESTEP` and syscall-exit work, and only clears TF from the pt_regs image when it was set by the kernel rather than by the traced task.

## Dependencies
Depends on ptrace thread flags, task register state, x86 debug MSR accessors, process memory reads through `access_process_vm()`, and optional LDT handling for segmented 32-bit code.

## Integration Points
Used by ptrace and signal/debug exception paths. The debug trap handlers in `traps.c` rely on the same task flags and on the invariant that block-step state is consistent with the hardware debug control register.

## Risks
The main risk is losing ownership tracking of TF and thereby either suppressing user-requested stepping or clearing user TF accidentally. Instruction decoding is intentionally lightweight and may be conservative. Cross-task changes to debugctl require the traced task not to be running, which is why ptrace freeze semantics matter.

## Test/Build Signals
Signals include correct ptrace single-step and block-step behavior across normal instructions, syscall entry/exit, and compat code segments. Build/runtime coverage depends on ptrace support and, for some paths, `CONFIG_MODIFY_LDT_SYSCALL` and `CONFIG_X86_64`.
