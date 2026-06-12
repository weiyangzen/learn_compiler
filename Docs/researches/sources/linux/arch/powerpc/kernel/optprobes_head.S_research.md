# Research: sources/linux/arch/powerpc/kernel/optprobes_head.S

## Purpose
Defines the executable optprobe detour slot area and the assembly template copied into that area for each optimized kprobe on PowerPC.

## Important APIs/Data Structures
Important symbols are the slot backing store `optinsn_slot` and template anchors `optprobe_template_entry`, `optprobe_template_op_address`, `optprobe_template_call_handler`, `optprobe_template_insn`, `optprobe_template_call_emulate`, `optprobe_template_ret`, and `optprobe_template_end`. The template constructs an in-memory `pt_regs` frame on the stack and uses placeholder `nop` sequences as patch points for immediate loads and branch targets.

## Control Flow
Execution enters through the copied template, allocates a full interrupt-style frame, saves GPRs and special registers, and on PPC64 reloads the kernel TOC from the PACA so callbacks can safely run even if the probed code came from a module. The template then loads the `optimized_kprobe` pointer into `r3`, passes the synthetic `pt_regs` pointer in `r4` to `optimized_callback`, sets up another call to `emulate_step` with the original instruction literal, restores the saved machine state from the frame, and finally branches back to the original instruction stream through a patched return slot.

## Dependencies
Depends on PowerPC register-save assembler macros, `pt_regs` layout offsets, PACA TOC reload support on PPC64, and C-side patching logic in `optprobes.c` that fills each placeholder.

## Integration Points
This file is not used directly by generic code; it is copied and patched by `arch_prepare_optimized_kprobe` in `optprobes.c`. It must therefore stay layout-compatible with the template index constants defined in that C file.

## Risks
The template is position-patched rather than symbol-relocated at normal link time, so even small layout edits can desynchronize the hard-coded template indices in `optprobes.c`. It also synthesizes a `pt_regs` frame manually, which means any mismatch with the expected register-save layout affects both handler callbacks and instruction emulation.

## Test/Build Signals
Build signals include successful linkage of all template labels and the slot symbol into the PowerPC kernel text. Runtime verification comes through optprobe preparation and execution paths that branch into the slot, call the expected helpers, and return cleanly. Regressions typically show up as crashes in optimized probe handling or failures to patch the template correctly.
