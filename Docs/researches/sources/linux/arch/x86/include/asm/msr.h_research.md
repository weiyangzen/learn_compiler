# Research: sources/linux/arch/x86/include/asm/msr.h

## Purpose
Implements the low-level x86 MSR access layer: raw `rdmsr`/`wrmsr` primitives, safe variants with exception-table handling, optional tracepoint hooks, and cross-CPU helper APIs.

## Important APIs/Data Structures
- `__rdmsr()` and `__wrmsrq()` are the bare primitives intended for pure MSR access with no extra behavior.
- `native_read_msr()`, `native_write_msr()`, `native_read_msr_safe()`, and `native_write_msr_safe()` are the main traced and/or fault-tolerant wrappers.
- Compatibility wrappers such as `rdmsr`, `wrmsr`, `rdmsrq`, `wrmsrq`, `wrmsrns`, and `rdpmc()` provide the conventional x86 interface.
- `msrs_alloc()`, `msrs_free()`, `msr_set_bit()`, `msr_clear_bit()`, and the `*_on_cpu` family handle batched or remote-CPU access patterns.

## Control Flow
- Raw accesses use explicit exception-table annotations (`EX_TYPE_RDMSR`, `EX_TYPE_WRMSR`, and safe variants) so faults can be converted into error returns instead of crashing the kernel.
- Tracing is layered on top of the native helpers and is only emitted when the relevant tracepoint is enabled, keeping the default fast path lean.
- The header chooses between paravirtual MSR wrappers and direct native implementations based on `CONFIG_PARAVIRT_XXL`, and between true SMP helpers and local inline fallbacks based on `CONFIG_SMP`.

## Dependencies
- Builds on `msr-index.h`, shared MSR structures, x86 assembly helpers, cpumasks, per-CPU storage, atomics, and tracepoint declarations.
- The header explicitly warns about include loops, which is itself an important dependency signal.

## Integration Points
- Used by microcode loading, speculative-mitigation code, Hyper-V support, PMU/perf, memory-encryption code, and any low-level x86 feature management that touches MSRs.
- The cross-CPU helpers integrate with stop-machine/IPI style infrastructure without forcing each caller to duplicate remote-access logic.

## Risks
- This header sits at the hardware boundary. Incorrect exception-table types, wrong tracing layering, or misuse of raw vs safe helpers can crash the kernel or hide faults.
- Because many paths are inline and hot, even small semantic changes can have broad performance or correctness consequences.

## Test/Build Signals
- Key build signals are `CONFIG_TRACEPOINTS`, `CONFIG_PARAVIRT_XXL`, and `CONFIG_SMP`.
- The existence of distinct raw, native, safe, and remote variants signals that the x86 tree expects heavy and varied MSR usage, including fault-prone or cross-CPU scenarios.
