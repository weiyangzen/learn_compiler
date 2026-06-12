# Research: sources/linux/arch/sparc/kernel/cherrs.S

## Purpose
Provides SPARC64 assembly trap vectors and TL1 handlers for Cheetah/Cheetah+ cache, ECC, and parity error handling.

## Important APIs/Data Structures
- Global trap-vector entry points include `cheetah_fecc_trap_vector`, `cheetah_fecc_trap_vector_tl1`, `cheetah_cee_trap_vector`, `cheetah_cee_trap_vector_tl1`, `cheetah_deferred_trap_vector`, and corresponding TL1 variants.
- Cheetah+ parity entries include `cheetah_plus_dcpe_trap_vector`, `cheetah_plus_icpe_trap_vector`, and TL1 helpers like `do_dcpe_tl1`.
- The vectors tail-call C helpers such as `cheetah_fast_ecc`, `cheetah_cee`, `cheetah_deferred_trap`, and `cheetah_plus_parity_error` after preparing machine state.

## Control Flow
Fast trap vectors first issue `membar #Sync`, disable parts of the cache via `ASI_DCU_CONTROL_REG` as needed, then jump into C helpers with a small argument indicating TL0/TL1 or data-vs-instruction parity. TL1 handlers perform additional safety checks, such as scanning lower trap levels for interrupt-global use before attempting recovery, incrementing parity occurrence counters, and clearing affected cache state.

## Dependencies
Depends on low-level SPARC64 trap conventions, ASI constants, cache-control bit definitions, and external symbols from the surrounding trap/CPU code such as `etrap_irq`, `rtrap_irq`, parity counters, and C handlers.

## Integration Points
Integrated directly into the SPARC64 trap table and CPU error-handling pipeline. The counters shown in `cpu.c` (`dcache_parity_tl1_occurred` and `icache_parity_tl1_occurred`) are updated by this assembly path.

## Risks
Extremely high-risk low-level code. It runs in fault context, manipulates privileged cache-control state, and makes assumptions about trap level, interrupt globals, and recoverability. A mistake can turn recoverable cache/parity faults into fatal system corruption.

## Test/Build Signals
Build signal is successful assembly and linkage into SPARC64 trap handling. Runtime validation is platform-specific error recovery and the parity counters exposed in `/proc/cpuinfo`.
