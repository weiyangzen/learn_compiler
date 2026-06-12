# Research: sources/linux/arch/x86/hyperv/mshv_vtl_asm.S

## Purpose
This assembly file performs the low-level register save/restore around the Hyper-V VTL return hypercall used to switch between virtual trust levels.

## Important APIs/Data Structures
- `__mshv_vtl_return_call` is the assembly entry point invoked from `hv_vtl.c`.
- It uses offsets from `mshv-asm-offsets.h` to load/store `struct mshv_vtl_cpu_context`.
- It calls the static-call trampoline `__mshv_vtl_return_hypercall`.

## Control Flow
- The function saves host callee-saved registers, loads most guest registers from the provided context, restores `cr2`, and stashes host `rax`/`rcx` on the stack.
- It zeroes `ecx` and calls the Hyper-V VTL return hypercall trampoline.
- After return, it captures guest `rax`/`rcx`/`rdx`/`cr2` back into the context, saves the remaining guest registers, restores host callee-saved registers, and returns.

## Dependencies
- Depends on the generated offsets header and on the static call key symbol being made addressable.
- Assumes the C side has already managed FPU state and VP assist page handoff.

## Integration Points
- This is the assembly half of `mshv_vtl_return_call()` in `hv_vtl.c`.
- Lives in `.noinstr.text` to avoid instrumentation interference.

## Risks
- Register-save discipline is exacting; any layout or calling-convention mismatch corrupts guest/host state.
- The code relies on NMI behavior preserving `cr2` semantics as described in the comments.

## Test/Build Signals
- Build success depends on the generated offsets header and static-call symbol accessibility.
- Runtime validation is successful VTL return transitions with correct register preservation.
