# Research: sources/linux/drivers/hv/hv_common.c

## Purpose
`hv_common.c` contains architecture-neutral Hyper-V initialization and utility code that must be built into the kernel when Hyper-V support is enabled. It manages shared globals, per-CPU hypercall input/output pages, panic/crash reporting, partition identification, CPU online/offline common state, extended capability queries, DMA setup, hibernation capability, weak architecture hooks, and Hyper-V status-to-errno/string conversion.

## Important APIs/Data Structures
- Globals include `hv_current_partition_id`, `hv_curr_partition_type`, `hv_nested`, `ms_hyperv`, `hv_vp_index`, `hv_max_vp_index`, `hyperv_pcpu_input_arg`, `hyperv_pcpu_output_arg`, and `hv_synic_eventring_tail`.
- `hv_common_init()` initializes crash reporting, per-CPU hypercall argument storage, event-ring tail storage, and VP index arrays.
- `hv_common_free()` releases common allocations and unregisters crash/sysctl state.
- `hv_common_cpu_init()` allocates per-CPU hypercall input/output pages and records the VP index.
- `hv_common_cpu_die()` frees root-partition event-ring tail state.
- `hv_get_partition_id()`, `get_vtl()`, and `hv_identify_partition_type()` query or classify partition identity.
- `hv_query_ext_cap()`, `hv_result_to_errno()`, and `hv_result_to_string()` are exported helper APIs.
- Weak hooks such as `hv_is_isolation_supported()`, `hv_ghcb_hypercall()`, and `hv_tdx_hypercall()` are defaults for architecture overrides.

## Control Flow
Early initialization calls `hv_common_init()`: it logs hypervisor version, configures panic-message defaults for isolated guests, registers sysctl and panic/die/kmsg dump handlers if crash MSRs are available, allocates per-CPU input and optional output pointers, allocates event-ring tail state for parent partitions, and initializes `hv_vp_index[]` to invalid values.

Per-CPU initialization allocates one or two contiguous Hyper-V pages as needed. In SNP/TDX guests without a paravisor, it marks those pages decrypted before publishing the input pointer to avoid early hypercall users observing encrypted memory. The CPU's VP index is read from `HV_MSR_VP_INDEX` and used to maintain `hv_max_vp_index`.

Crash reporting either sends register-only panic state from notifiers or uses a kmsg dumper to copy panic log text into `hv_panic_page` and notify the host through crash MSRs. Cleanup unregisters these hooks and frees the page.

Extended capability queries are cached after one `HV_EXT_CALL_QUERY_CAPABILITIES` hypercall. Status conversion uses a static mapping table and falls back to `-EIO` or a generic string for unknown codes.

## Dependencies
The file depends on ACPI, EFI/random seeding, sysctl, panic/die notifiers, kmsg dump, DMA ops, memory encryption helpers, Hyper-V HDK definitions, and architecture-specific `<asm/mshyperv.h>` hooks.

## Integration Points
Low-level VMBus and balloon code rely on per-CPU hypercall buffers, partition IDs, VP indexes, capability queries, isolation hooks, and status conversion. Architecture code may override weak functions for isolation, interrupt setup, VMBus handlers, crash/kexec handlers, GHCB/TDX hypercalls, SynIC proxy registers, and cleanup. `hv_balloon.c` uses `hv_query_ext_cap()` for cold memory discard support.

## Risks
Publishing per-CPU input pages before encryption transitions complete can break fully enlightened CoCo guests. Panic reporting must avoid duplicate notifications and must remain safe in panic context. Root partition detection must ignore root privileges when isolation is active to avoid exposing confidential guest memory. Cached capability queries assume capabilities do not change at runtime. Status mapping contains duplicate status entries with different errno values; first-match behavior matters.

## Test/Build Signals
Signals include Hyper-V version logs, crash sysctl registration, kmsg dump registration, panic notification behavior, ACPI OEM0 entropy seeding, CPU hotplug initialization, VP index values, extended capability query logs, CoCo boot paths, root/L1VH partition logs, and callers receiving expected errno/string mappings from Hyper-V statuses.
