# Research: sources/linux/arch/arm/probes/kprobes/opt-arm.c

## Purpose
This file implements ARM optprobes, the jump-optimization path that replaces a normal kprobe breakpoint with a direct branch to a synthesized out-of-line template. The template preserves register state, invokes the optimized-probe callback, optionally executes the original instruction directly, and then resumes execution past the probed site.

## Important APIs/Data Structures
- The global assembly block defines the optprobe template and exported labels such as `optprobe_template_entry`, `optprobe_template_sub_sp`, and `optprobe_template_restore_orig_insn`.
- Template index macros `TMPL_*` convert those labels into array offsets for patching the copied template.
- `arch_prepared_optinsn()` reports whether an optimized instruction buffer has been prepared.
- `arch_check_optimized_kprobe()` validates whether overlapping optimized probes are possible on ARM; here it always returns 0.
- `arch_prepare_optimized_kprobe()` allocates and patches the template for a specific probe.
- `optimized_callback()` runs the optprobe pre-handler path and falls back to single-step execution when direct execution of the original instruction is unsafe.
- `arch_optimize_kprobes()`, `arch_unoptimize_kprobe()`, `arch_unoptimize_kprobes()`, and `arch_remove_optimized_kprobe()` manage the optimize/unoptimize lifecycle.

## Control Flow
Preparation begins with `can_optimize()`, which rejects probes with unknown stack use or stack requirements too large for the template’s simple immediate stack adjustment. `arch_prepare_optimized_kprobe()` then allocates an optimized instruction slot, verifies that a relative branch from the probe site can reach the slot, copies the assembly template, patches the stack reservation and callback address, and tries to embed the original instruction directly into the restore path.

Direct execution is only enabled when `register_usage_flags` shows the original instruction does not use PC and `arm_gen_branch()` can branch from the template back to the post-probe address. If so, the restore sequence reloads all registers except PC, executes the original instruction inline, and branches back. Otherwise, `optimized_callback()` will invoke the normal single-step handler after running the pre-handler path.

At optimization time, `arch_optimize_kprobes()` backs up the replaced instruction bytes, generates a branch from the original site to the prepared template, preserves the original condition bits, and installs the branch via the synchronized breakpoint-removal text patch path.

## Dependencies
- Generic optimized kprobe infrastructure from Linux.
- Text patching and branch-generation helpers from `asm/text-patching.h` and `asm/insn.h`.
- `register_usage_flags` and `stack_space` metadata populated during normal probe preparation.
- Current-kprobe state and helper routines from `core.c`.

## Integration Points
- `core.c` prepares ordinary probes first; optprobes layer on top of that decoded metadata rather than replacing the decode stage.
- `checkers-arm.c` is critical because optprobe eligibility depends on accurate `stack_space` and `register_usage_flags`.
- The Makefile only includes this file on non-Thumb builds and when `CONFIG_OPTPROBES` is enabled.

## Risks
- The assembly template is tightly coupled to `struct pt_regs` layout and ARM calling conventions.
- The relative branch range check is architecture-specific and easy to miscompute.
- Direct execution is gated only on PC usage. Any missing register-usage bit from the checker layer could make the in-template execution path unsafe.
- Stack reservation is limited to small immediates; future changes to `struct pt_regs` size or stack accounting can silently reduce optimization coverage.

## Test/Build Signals
- There is no optprobe-specific test file in this subset, so validation depends on the generic kprobe tests plus configuration-specific runtime exercise.
- The file’s ARM-only inclusion and dependence on `CONFIG_OPTPROBES` are explicit in the Makefile.
