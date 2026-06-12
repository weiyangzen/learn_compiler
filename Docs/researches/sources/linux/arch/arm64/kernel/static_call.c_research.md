# Research: sources/linux/arch/arm64/kernel/static_call.c

## Purpose
- Implements the arm64 backend for static call retargeting.
- Rewrites the literal function pointer associated with a static-call trampoline.

## Important APIs/Data Structures
- `arch_static_call_transform(void *site, void *tramp, void *func, bool tail)` is the only function in the file.
- `__static_call_return0` is used as the fallback target when `func == NULL`.
- `aarch64_insn_adrp_get_offset`, `aarch64_insn_decode_immediate`, and `aarch64_insn_write_literal_u64` decode and patch the trampoline's literal slot.

## Control Flow
- Determines the target literal address by decoding the trampoline's `adrp` plus immediate-offset sequence.
- Writes the new function pointer into that literal location and warns once if the patching helper fails.

## Dependencies
- Depends on `linux/static_call.h`, memory constants, and arm64 text-patching helpers.
- Assumes the trampoline layout matches the decode logic exactly.

## Integration Points
- Used by the generic static call framework when a call site target changes at runtime.
- Interacts with arm64-generated trampoline code rather than patching the call instruction directly in this file.

## Risks
- The implementation is compact but brittle: if the trampoline instruction sequence changes, literal decoding breaks.
- Only the literal is patched; any mismatch with text permissions or patching synchronization surfaces here as a warning.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL(arch_static_call_transform)` marks this as the architecture hook used outside this compilation unit.
- The absence of extra logic is a signal that correctness depends more on ABI/layout contracts than local control complexity.
