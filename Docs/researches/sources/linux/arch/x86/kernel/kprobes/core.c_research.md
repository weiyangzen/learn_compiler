# Research: sources/linux/arch/x86/kernel/kprobes/core.c

## Purpose
This file contains the main x86 kprobes implementation. It validates probe locations, copies and optionally rewrites original instructions into executable slots, patches live text with `int3`, emulates control-flow-sensitive instructions, handles nested probes, and services breakpoint and fault exceptions during probe execution.

## Important APIs/data structures
- Per-CPU state:
  - `DEFINE_PER_CPU(struct kprobe *, current_kprobe)`
  - `DEFINE_PER_CPU(struct kprobe_ctlblk, kprobe_ctlblk)`
- Instruction utilities: `synthesize_reljump()`, `synthesize_relcall()`, `can_boost()`, `recover_probed_instruction()`, `__copy_instruction()`.
- Probe preparation/patching: `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`, `arch_remove_kprobe()`.
- Emulation helpers: `prepare_emulation()` plus opcode-specific emulators for IF modifiers, returns, direct and indirect calls/jumps, conditional jumps, and loops.
- Execution helpers: `setup_singlestep()`, `resume_singlestep()`, `kprobe_post_process()`, `reenter_kprobe()`.
- Exception entry points: `kprobe_int3_handler()` and `kprobe_fault_handler()`.
- Blacklist/init hooks: `arch_populate_kprobe_blacklist()`, `arch_init_kprobes()`.

## Control flow
Probe registration starts in `arch_prepare_kprobe()`, which rejects reserved text and invalid probe addresses, allocates an instruction slot, recovers the original instruction bytes, decodes them, decides whether software emulation is needed, and appends either a trailing `int3` or a booster jump. `arch_arm_kprobe()` then patches the first byte at the live address to `INT3`. When execution hits that breakpoint, `kprobe_int3_handler()` looks up the probe, initializes per-CPU state, runs the user pre-handler, and either enters a detour/single-step path or exits if the handler redirected `%ip`. Single-step completion is detected by a second `int3` in the copied instruction slot, at which point `resume_singlestep()` restores flags and original instruction flow before `kprobe_post_process()` runs post-handlers and unwinds nested-probe state. `kprobe_fault_handler()` handles faults occurring while executing the copied instruction, rewinding `%ip` back to the original probe site so generic fault handling can continue.

## Dependencies
- x86 instruction decoder and text patching helpers.
- Generic kprobes core and perf text poke notification support.
- `kallsyms_lookup_size_offset()` and exception tables for instruction-boundary and faultability checks.
- Optional interactions with KGDB, CFI trap decoding, ftrace-modified text, and optprobes via `common.h`.

## Integration points
- Provides the architecture hooks required by generic kprobes.
- Coordinates with optprobes and kprobes-on-ftrace for alternate execution paths and instruction recovery.
- Shares text-modification infrastructure with jump labels, alternatives, and kgdb.

## Risks
- Probe placement validation is complex and architecture-specific; missing a reserved or control-sensitive instruction could corrupt execution.
- Nested probe handling depends on precise per-CPU state transitions; bugs can produce endless reentry loops and trigger `BUG()`.
- Instruction-copy logic must preserve RIP-relative semantics and avoid exception-masking or prefixed instructions that cannot be safely single-stepped.
- Live text patching and perf notifications must stay synchronized or tracing/profiling may observe inconsistent text.

## Test/build signals
- Build coverage comes from x86 kprobes-enabled kernels, with additional paths under KGDB, CFI, and optprobes.
- Runtime signals include successful placement/removal of probes, correct pre/post handler invocation, and absence of “Unrecoverable kprobe” errors.
- Fault and nested-probe behavior are key stress paths for validation.
