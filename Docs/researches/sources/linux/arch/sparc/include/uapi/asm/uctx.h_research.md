# Research: sources/linux/arch/sparc/include/uapi/asm/uctx.h

## Purpose
Defines SPARC64 `ucontext_t` and machine-context register/FPU layouts used by `getcontext`/`setcontext` style interfaces.

## Important APIs/Data Structures
- `MC_*` register indices and `mc_greg_t`/`mc_gregset_t` define general-register indexing.
- `struct mc_fq`, `struct mc_fpu`, `mc_fpu_t`, `mcontext_t`, and `struct ucontext` define the full saved machine context including FPU queue state.

## Control Flow
User-space context management and signal machinery save and restore register/FPU state according to these layouts. The indexed general-register array plus explicit `mc_fp`/`mc_i7` fields defines how machine state is serialized.

## Dependencies
Relies on `sigset_t` from surrounding signal headers/types but is otherwise self-contained.

## Integration Points
Consumed by libc/ucontext implementations and by any SPARC64 user code that inspects or manipulates saved execution contexts.

## Risks
ABI-critical structure layout and register ordering. The FPU union and queued-instruction representation must remain stable for compatibility.

## Test/Build Signals
Build signal is correct compilation of ucontext-capable userland against exported headers.
