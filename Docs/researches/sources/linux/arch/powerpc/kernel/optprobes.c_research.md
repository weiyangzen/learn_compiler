# Research: sources/linux/arch/powerpc/kernel/optprobes.c

## Purpose
Implements PowerPC optprobes, the kprobe optimization path that replaces repeated breakpoint traps with a direct branch into a detour buffer containing inlined handler/emulation logic.

## Important APIs/Data Structures
Important entry points are `alloc_optinsn_page`, `free_optinsn_page`, `arch_prepare_optimized_kprobe`, `arch_optimize_kprobes`, `arch_unoptimize_kprobe`, `arch_unoptimize_kprobes`, `arch_remove_optimized_kprobe`, and `arch_within_optimized_kprobe`. The implementation uses template offsets into `optprobes_head.S`, `struct optimized_kprobe`, and the architecture detour-buffer state stored in `op->optinsn`.

## Control Flow
Preparation starts in `can_optimize`, which rejects module addresses and conditional branches, then uses instruction analysis and dummy register state to determine the post-emulation NIP. `arch_prepare_optimized_kprobe` allocates a slot in the fixed instruction page, checks that both the forward branch to the detour and the return branch back to normal code fit within PowerPC’s branch range, copies the assembly template, patches in the optimized-kprobe pointer, patches calls to `optimized_callback` and `emulate_step`, loads the original instruction literal, and adds the return branch. `arch_optimize_kprobes` then atomically replaces the probed instruction with a branch into the prepared detour. Unoptimization simply re-arms the normal breakpoint form.

## Dependencies
Depends on generic kprobes infrastructure, PowerPC instruction analysis and emulation, branch synthesis/text patching, the shared optprobe template assembly, and symbol lookup for `optimized_callback` and `emulate_step`.

## Integration Points
The file is the architecture optimization backend for generic optprobes. It interacts closely with `optprobes_head.S`, the kprobe recursion state in `current_kprobe`, and the text patching/cacheflush machinery used to rewrite executable kernel text.

## Risks
The optimization assumes both branch legs fit within relative branch range and that the detour buffer is in kernel text, not vmalloc, precisely to satisfy that constraint. Any mistake in post-emulation NIP calculation, register-save template patching, or probe disable timing can redirect execution incorrectly or make nested probes unrecoverable.

## Test/Build Signals
Build signals include `CONFIG_OPTPROBES`/kprobes support and successful linkage of the detour template symbols. Runtime evidence is a probe transitioning from trap-based handling to optimized branch-based handling without changing semantics. Failures tend to appear as preparation-time `-EILSEQ`/`-ERANGE`, missed probes, or crashes in the detour path.
