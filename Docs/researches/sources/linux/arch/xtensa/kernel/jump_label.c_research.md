# Research: sources/linux/arch/xtensa/kernel/jump_label.c

## Purpose
- Provides Xtensa's static-key patching backend by rewriting in-place jump instructions or NOPs, with SMP-safe instruction-cache synchronization.

## Important APIs/Data Structures
- `arch_jump_label_transform()` plus internal text-patching helpers `local_patch_text()`, `patch_text_stop_machine()`, and `patch_text()`.
- Instruction encodings `J_INSN`, `NOP_INSN`, `J_OFFSET_MASK`, and `J_SIGN_MASK`.

## Control Flow
- `arch_jump_label_transform()` computes the branch displacement from the jump-entry metadata, validates it against Xtensa's short jump range, then synthesizes either a jump instruction or a no-op encoding.
- UP kernels patch under local IRQ disable; SMP kernels use `stop_machine_cpuslocked()` so one CPU writes the text while others spin until they can invalidate their I-caches.

## Dependencies
- Depends on `linux/jump_label.h`, `linux/stop_machine.h`, and Xtensa cache-flush helpers.

## Integration Points
- Used by the generic static-key infrastructure to toggle branch sites in kernel text at runtime.

## Risks
- Runtime text patching is inherently risky. The displacement math is endianness-sensitive and range-limited, and cache invalidation must be synchronized across CPUs.

## Test/Build Signals
- Build signal is successful compilation for both endian variants and SMP or UP modes.
- Runtime signals are stable static-key enable/disable transitions with no stale instruction fetches.
