# Research: sources/linux/arch/x86/lib/msr-smp.c

## Purpose
Implements cross-CPU Model Specific Register access helpers for x86. The file lets callers read or write one MSR on a chosen CPU, on a CPU mask, or through "safe" variants that tolerate absent or faulting MSRs.

## Important APIs/Data Structures
`rdmsr_on_cpu()`, `rdmsrq_on_cpu()`, `wrmsr_on_cpu()`, `wrmsrq_on_cpu()`, `rdmsr_on_cpus()`, `wrmsr_on_cpus()`, `rdmsr_safe_on_cpu()`, `wrmsr_safe_on_cpu()`, and `wrmsrq_safe_on_cpu()` are the exported entry points. Core state lives in `struct msr_info`, `struct msr`, and the local `struct msr_info_completion` wrapper that adds a `struct completion`.

## Control Flow
Single-CPU helpers populate an `msr_info`, invoke `smp_call_function_single()` or `smp_call_function_single_async()`, and let the remote callback execute `rdmsr`, `wrmsr`, `rdmsr_safe`, or `wrmsr_safe`. Multi-CPU helpers route through `__rwmsr_on_cpus()`, which executes locally when the current CPU is in the mask and then fans out with `smp_call_function_many()`.

## Dependencies
Depends on SMP/core-kernel primitives from `<linux/smp.h>`, completions from `<linux/completion.h>`, preemption pinning via `get_cpu()/put_cpu()`, and MSR definitions from `<asm/msr.h>`. The safe paths also depend on call-single-data initialization through `INIT_CSD()`.

## Integration Points
The file exports its helpers for other x86 code and modules through `EXPORT_SYMBOL()`. It also expects `struct msr __percpu *` arrays allocated elsewhere, matching the allocation helpers in `arch/x86/lib/msr.c`.

## Risks
Incorrect CPU targeting or stale cpumasks would read/write the wrong hardware state. The non-safe variants assume the MSR exists and can fault catastrophically if used on unsupported registers; the "safe" variants trade speed for fault containment.

## Test/Build Signals
No self-tests are defined here. Build and integration signals are the `EXPORT_SYMBOL()` markers and reliance on standard x86 SMP/MSR infrastructure; successful link/use implies the arch MSR interfaces and per-CPU data layout are present.
