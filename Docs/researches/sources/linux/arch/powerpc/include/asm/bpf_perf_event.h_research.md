# Research: sources/linux/arch/powerpc/include/asm/bpf_perf_event.h

## Purpose
Defines the architecture-specific register type exposed to BPF perf-event programs on PowerPC. It is a tiny compatibility alias layer.

## Important APIs/Data Structures
The only API is `typedef struct user_pt_regs bpf_user_pt_regs_t;` after including `asm/ptrace.h`.

## Control Flow
No runtime logic exists; the alias lets generic BPF/perf code name the architecture register snapshot type consistently.

## Dependencies
Depends on `user_pt_regs` being defined in the PowerPC ptrace header. It also depends on the generic BPF perf-event infrastructure expecting this typedef hook.

## Integration Points
Used wherever BPF perf-event programs or helper code need the arch-specific register-view type on PowerPC.

## Risks
If `user_pt_regs` changes incompatibly, BPF user expectations and helper implementations may drift. The header itself is simple, but it sits on an ABI-sensitive boundary.

## Test/Build Signals
Build signal is successful compilation of BPF/perf code on PowerPC. Runtime signals are correct register access from BPF perf-event contexts.
