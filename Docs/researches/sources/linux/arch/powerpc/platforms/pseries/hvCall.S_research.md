# Research: sources/linux/arch/powerpc/platforms/pseries/hvCall.S

## Purpose
This assembly file provides the low-level pSeries hypervisor call entry points used throughout the platform. It implements variants for hcalls with no return buffer, four-word return buffers, and nine-word return buffers, including raw real-mode-safe versions and optional tracepoint instrumentation.

## Important APIs/data structures
The exported entry points are `plpar_hcall_norets_notrace`, `plpar_hcall_norets`, `plpar_hcall`, `plpar_hcall_raw`, `plpar_hcall9`, and `plpar_hcall9_raw`. Instrumentation is controlled by the `HCALL_INST_PRECALL`, `HCALL_INST_POSTCALL_*`, and `HCALL_BRANCH()` macros, which route into `__trace_hcall_entry` and `__trace_hcall_exit` when tracepoints are active.

## Control flow
Each wrapper saves enough call-clobbered state to preserve the ABI around the `HVSC` instruction, rearranges arguments into the register convention expected by the hypervisor, executes the hypervisor call, clears `PACASRR_VALID`, restores condition registers, and returns the hypervisor status in `r3`. Variants with return buffers store the hypervisor outputs into the caller-provided memory before returning. Raw variants omit tracepoint or per-CPU-statistics interactions so they remain safe in real mode during kexec or crash handling.

## Dependencies
The file depends on powerpc assembly macros, processor register definitions, PACA layout offsets, and optional tracepoint/jump-label infrastructure.

## Integration points
These entry points are the machine-level foundation beneath C wrappers and platform services such as RTAS wrappers, `hvconsole.c`, `cmm.c`, `htmdump.c`, and other hypervisor-facing pSeries code.

## Risks
This code is architecture-critical and any ABI mistake corrupts all hypervisor interactions. The instrumented and raw variants must stay behaviorally aligned except for tracing side effects. Real-mode constraints also mean changes must avoid touching state not guaranteed to exist in the RMO region.

## Test/build signals
Build success is the first gate because assembly and ABI mismatches fail loudly. Runtime validation comes indirectly through every successful hcall consumer. `CONFIG_TRACEPOINTS` and `CONFIG_JUMP_LABEL` materially change the generated control flow, while kexec/kdump paths specifically exercise the raw entry points.
