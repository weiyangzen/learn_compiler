# Research: sources/linux/arch/x86/include/asm/trace/hyperv.h

## Purpose
Defines tracepoints for x86 Hyper-V paravirtual MMU flush and IPI operations so the guest kernel can expose Hyper-V-specific interrupt and TLB activity to tracing tools.

## Important APIs/Data Structures
The file declares `TRACE_EVENT` instances for `hyperv_mmu_flush_tlb_multi`, `hyperv_nested_flush_guest_mapping`, `hyperv_nested_flush_guest_mapping_range`, `hyperv_send_ipi_mask`, and `hyperv_send_ipi_one`. Event payloads summarize cpumask width, `struct mm_struct *`, flush address ranges, guest address-space identifiers, return codes, and interrupt vectors rather than embedding full Hyper-V protocol objects.

## Control Flow
When `CONFIG_HYPERV` is enabled, Hyper-V MMU and IPI paths emit these events around their hypercall-facing operations. Each tracepoint reduces the runtime state to a compact snapshot in `TP_fast_assign`, for example turning a cpumask into `cpumask_weight(cpus)` and extracting `info->mm`, `info->start`, and `info->end`.

## Dependencies
This header depends on `linux/tracepoint.h` and on types coming from Hyper-V/TLB code, notably `struct flush_tlb_info`, `struct mm_struct`, `u64`, and `struct cpumask`. The declarations are entirely compiled out when `CONFIG_HYPERV` is not enabled.

## Integration Points
It integrates with the Hyper-V x86 paravirtual backend and Linux trace infrastructure. Consumers are tracing and performance-analysis tools trying to correlate guest-visible TLB shootdowns or synthetic IPIs with scheduler or MM behavior.

## Risks
The events intentionally compress cpumasks to counts, which is good for overhead but loses exact target identity. They also report Hyper-V return codes without interpretation, so downstream analysis must understand the underlying hypercall contract to separate expected fallbacks from true failures.

## Test/Build Signals
`CONFIG_HYPERV` is the primary build signal: without it, the header contributes only trace metadata scaffolding. Runtime validation would be seeing the `hyperv:*` events fire on Hyper-V guests during TLB invalidation and IPI-heavy activity, with plausible CPU counts and address ranges.
