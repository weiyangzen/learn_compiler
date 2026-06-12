# Research: sources/linux/arch/arm64/kernel/probes/uprobes.c

## Purpose
- Implements the arm64 architecture backend for uprobes and uretprobes, including instruction analysis, execute-out-of-line setup, single-step management, and guarded control stack-aware return hijacking.
- Shares the same decoder/simulator substrate as kprobes but adapts it to user text and per-task execution context.

## Important APIs/Data Structures
- `arch_uprobe_analyze_insn()`: validates probed user instructions and decides whether simulation is needed.
- `arch_uprobe_pre_xol()` / `arch_uprobe_post_xol()` / `arch_uprobe_abort_xol()`: manage execute-out-of-line state and single-stepping.
- `arch_uprobe_skip_sstep()`: directly simulates instructions that do not need a slot.
- `arch_uretprobe_hijack_return_addr()`: rewrites user LR, and if GCS is active, rewrites the GCS return entry too.

## Control Flow
- Slot setup copies instruction bytes into an XOL page and performs I-cache synchronization only when content changed.
- Analysis rejects AArch32 tasks and misaligned addresses, then classifies the instruction with `arm_probe_decode_insn()`.
- During execution, pre-XOL redirects PC to the slot and enables single-step; post-XOL advances back to the original stream and disables stepping.
- For return probes, hijacking validates that LR and the current GCS entry match before replacing both with the trampoline address.

## Dependencies
- Depends on generic uprobes, cacheflush helpers, task fault code state, and `asm/gcs.h` helpers.
- Uses shared decoder/simulator interfaces from `decode-insn.c`.

## Integration Points
- Hooks into generic uprobe notifier flow via the `arch_uprobe_*` entry points and debug handlers `uprobe_brk_handler()`/`uprobe_single_step_handler()`.
- Couples closely to guarded control stack semantics for modern userspace return interception.

## Risks
- User-mode probing must preserve architectural behavior exactly; LR/GCS mismatch handling shows this path is control-flow sensitive.
- AArch32 probing is intentionally unsupported, so cross-ABI callers must avoid this backend.
- Fault-code sentinel logic is subtle but required to distinguish XOL instruction traps from ordinary events.

## Test/Build Signals
- Built with `CONFIG_UPROBES`.
- Runtime signals include `-EOPNOTSUPP` for AArch32, `-EINVAL` for invalid instructions, and GCS-triggered `SIGSEGV` on unsafe retprobe hijacks.

