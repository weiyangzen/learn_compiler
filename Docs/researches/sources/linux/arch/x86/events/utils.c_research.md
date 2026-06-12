# Research: sources/linux/arch/x86/events/utils.c

## Purpose
This file provides x86 branch-type decoding helpers used when perf reconstructs branch stack semantics from source and target instruction pointers.

## Important APIs/Data Structures
- `decode_branch_type(struct insn *insn)` maps decoded opcode forms to `X86_BR_*` categories.
- `branch_type()` and `branch_type_fused()` are exported helpers for normal and fusion-aware classification.
- `common_branch_type()` normalizes x86-specific branch classes through the `branch_map[]` table.
- The code uses `struct insn` from the x86 instruction decoder and branch constants declared in `perf_event.h`.

## Control Flow
- The classifier first validates `from`/`to`, early-outs on aborts, and decides whether to fetch bytes from user or kernel text.
- It initializes the x86 instruction decoder with the correct 32/64-bit mode and decodes the instruction at `from`.
- If fusion-aware mode is requested and the first instruction is not a branch, it walks forward within `MAX_INSN_SIZE` until a branch is found or decoding fails.
- It then augments the branch class with privilege-level information and identifies user-to-kernel transitions that are really IRQ/trap/fault paths.

## Dependencies
- Uses `<asm/insn.h>` for instruction decoding.
- Uses user copy helpers, kernel text validation, and current register-mode inspection from core x86 code.

## Integration Points
- Consumed by LBR and branch-stack sampling paths that need semantic branch labels instead of raw IP pairs.
- `common_branch_type()` bridges x86-private branch classes to the more generic perf branch taxonomy.

## Risks
- The code intentionally treats some malformed or inaccessible instruction streams as `X86_BR_NONE`; that is safe but can reduce branch fidelity.
- Kernel address validation is security-sensitive because userspace can influence logged IPs.
- Instruction-fusion heuristics improve accuracy on some CPUs but can still misclassify unusual instruction sequences.

## Test/Build Signals
- Runtime quality shows up in branch-stack samples, call/jump attribution, and ring-transition classification in perf tooling.
- Builds depend on the x86 decoder interfaces and on branch-type constants staying synchronized with `perf_event.h`.
