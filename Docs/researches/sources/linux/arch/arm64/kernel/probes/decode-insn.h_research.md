# Research: sources/linux/arch/arm64/kernel/probes/decode-insn.h

## Purpose
- Defines the small public interface for arm64 probe instruction decoding.
- Documents the atomic-context scan bound used when screening exclusive sequences for kprobes.

## Important APIs/Data Structures
- `MAX_ATOMIC_CONTEXT_SIZE`: 128-byte recommendation translated into a probe opcode count.
- `enum probe_insn`: decode result contract shared by kprobes and uprobes.
- Prototypes for `arm_probe_decode_insn()` and `arm_kprobe_decode_insn()`.

## Control Flow
- No runtime control flow; this file constrains how callers interpret decoder outcomes and how far kprobes may scan backward.

## Dependencies
- Includes `asm/kprobes.h` for architecture-specific probe structures and types.

## Integration Points
- Consumed by `decode-insn.c`, `kprobes.c`, and `uprobes.c`.
- The enum values drive whether callers allocate an out-of-line slot or rely on instruction simulation.

## Risks
- Changing enum semantics or the atomic scan bound would subtly alter both kernel and user probing behavior.
- Header/API drift would break shared decoder consumers first at compile time.

## Test/Build Signals
- Build integration is the main signal; there is no standalone runtime logic here.
- Correctness is indirectly exercised by probe registration and execution paths.

