# Research: sources/linux/include/asm-generic/mshyperv.h

## Purpose
Defines generic Microsoft Hyper-V guest/root interfaces, feature state, hypercall wrappers, VP-set helpers, and stubs for non-Hyper-V builds.

## Important APIs/Data Structures
- Inline functions: `AEOI`, `hv_numa_node_to_pxm_info`, `hv_result`, `hv_result_success`, `hv_repcomp`, `hv_do_rep_hypercall_ex`, `hv_do_rep_hypercall`, `hv_generate_guest_id`, `hv_cpu_number_to_vp_number`, `__cpumask_to_vpset`, `cpumask_to_vpset`, `cpumask_to_vpset_skip`, `hv_identify_partition_type`, `hv_is_hyperv_initialized`, `hv_is_hibernation_supported`, `hyperv_cleanup`, `ms_hyperv_late_init`, `hv_is_isolation_supported`, and 14 more.
- Macros and aliases: `VTPM_BASE_ADDRESS`, `VP_INVAL`, `_hv_status_fmt(fmt)`, `hv_status_printk(level, status, fmt, ...)`, `hv_status_err(status, fmt, ...)`, `hv_status_debug(status, fmt, ...)`.
- Data declarations: struct `ms_hyperv_info`, struct `hv_proximity_domain_info`, enum `hv_partition_type`, enum `hv_isolation_type`, 9 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`AEOI()`, `hv_numa_node_to_pxm_info()`, `hv_result()`, `hv_result_success()`, `hv_repcomp()`, `hv_do_rep_hypercall_ex()`, `hv_do_rep_hypercall()`, `hv_generate_guest_id()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_HYPERV`, `CONFIG_HYPERV_VTL_MODE`, `CONFIG_MSHV_ROOT`. Error paths are encoded as negative errno-style values where the fallback cannot complete the requested architecture operation. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/types.h>`, `<linux/atomic.h>`, `<linux/bitops.h>`, `<acpi/acpi_numa.h>`, `<linux/cpumask.h>`, `<linux/nmi.h>`, `<asm/ptrace.h>`, `<hyperv/hvhdk.h>`.
- Configuration symbols: `CONFIG_HYPERV`, `CONFIG_HYPERV_VTL_MODE`, `CONFIG_MSHV_ROOT`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- Virtualization hooks must keep stub behavior cheap for non-virtualized builds while matching hypervisor calling conventions when enabled.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_HYPERV`, `CONFIG_HYPERV_VTL_MODE`, `CONFIG_MSHV_ROOT`.
- Virtualized boot tests with and without the relevant hypervisor configuration verify both real hooks and stubs.
