# Research: sources/linux/arch/x86/kernel/kprobes/opt.c

## Purpose
This file implements x86 optprobes, which replace an `int3`-based kprobe with a direct relative jump into an out-of-line detour buffer. The detour executes a register-save template, calls the optimized callback, runs copied original instructions, and jumps back, reducing trap overhead for eligible probes.

## Important APIs/data structures
- `__recover_optprobed_insn()`: reconstructs original bytes from optimized sites for later analysis.
- Template support: `optprobe_template_entry`, `optprobe_template_clac`, `optprobe_template_val`, `optprobe_template_call`, and `optprobe_template_end`.
- `optimized_callback()`: common callback executed from the detour buffer.
- Eligibility logic: `copy_optimized_instructions()`, `insn_is_indirect_jump()`, `insn_jump_into_range()`, `can_optimize()`, `arch_check_optimized_kprobe()`.
- Slot lifecycle: `arch_prepare_optimized_kprobe()`, `arch_remove_optimized_kprobe()`, `__arch_remove_optimized_kprobe()`.
- Live-site transitions: `arch_optimize_kprobes()`, `arch_unoptimize_kprobe()`, `arch_unoptimize_kprobes()`.
- `setup_detour_execution()`: hands normal kprobe execution over to the optimized out-of-line buffer.

## Control flow
Optimization begins when `arch_prepare_optimized_kprobe()` verifies the probe site is safe: the surrounding function must be decodable, large enough, free of forbidden jumps into the patch window, and not reserved by ftrace, alternatives, jump labels, or static calls. It then allocates an optinsn slot, copies a trampoline template, copies enough original instructions to cover a 5-byte jump, patches in the probe pointer and callback call, and appends a return jump back to the original text after the overwritten region. Once RCU synchronization guarantees the post-`int3` bytes are unused, `arch_optimize_kprobes()` replaces the live `int3` plus following bytes with a `JMP rel32` to the detour and saves the overwritten displacement bytes. Unoptimization restores an `int3` first, syncs CPUs, then restores the remaining bytes.

## Dependencies
- Core kprobes helpers from `common.h`.
- Text reservation checks from ftrace, alternatives, jump labels, and static calls.
- Instruction decoder, text patching, perf text poke notifications, and out-of-line slot allocators.
- Architecture feature checks such as SMAP and branch-mitigation config gates.

## Integration points
- Extends the base x86 kprobes implementation when `CONFIG_OPTPROBES` is enabled.
- Cooperates with the normal `kprobe_int3_handler()` via `setup_detour_execution()`.
- Instruction recovery paths in `core.c` depend on optprobe-aware reconstruction.

## Risks
- The live-site overwrite spans 5 bytes, so mis-decoding or missing an incoming jump target would redirect execution incorrectly.
- Address-range limitations of `rel32` jumps can reject probes or, if mishandled, generate invalid detours.
- Optimization must coexist with many other text modifiers; the reserved-text checks are critical.
- Unoptimization is a staged restore because the trailing 4 bytes are unsafe to write before the `int3` lands.

## Test/build signals
- Build coverage depends on `CONFIG_OPTPROBES`.
- Runtime signals include successful transition from regular kprobe to optimized jump path and correct rollback on unoptimization.
- Stress cases include jump-table-heavy code, nested probes, and coexistence with other text patching subsystems.
