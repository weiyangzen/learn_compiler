# Research: sources/linux/arch/arm64/kernel/probes/kprobes_trampoline.S

## Purpose
- Provides the minimal arm64 kretprobe trampoline entry used as the synthetic return address for return probes.
- Forces a breakpoint exception instead of executing any real return-path logic in the trampoline itself.

## Important APIs/Data Structures
- `__kretprobe_trampoline`: assembly entry symbol consumed by `arch_prepare_kretprobe()` and checked by `kretprobe_brk_handler()`.
- `brk #KRETPROBES_BRK_IMM`: architecture-defined trigger for the kretprobe return trap path.

## Control Flow
- The trampoline is entered when a probed function returns with LR replaced.
- It immediately raises the reserved BRK exception; `kretprobe_brk_handler()` in `kprobes.c` detects this PC and redirects execution to the generic trampoline handler.
- `ASM_BUG()` ensures any accidental fallthrough is fatal.

## Dependencies
- Depends on assembly linkage helpers and the breakpoint immediate constant expected by the C-side kretprobe handler.

## Integration Points
- Linked into the kprobes backend only when `CONFIG_KPROBES` is enabled.
- Serves as the handoff point between normal function returns and the kretprobe bookkeeping path.

## Risks
- Any mismatch between the symbol address, BRK immediate, and the C handler recognition logic would break all kretprobes.
- Because there is no recovery path inside the trampoline, accidental execution beyond the BRK is treated as a hard bug.

## Test/Build Signals
- Build inclusion is controlled by `probes/Makefile`.
- Runtime success is visible indirectly when kretprobes can intercept and resume returns correctly.

