# Research: sources/linux/arch/s390/mm/extmem.c

## Purpose
Implements z/VM DCSS external-memory segment discovery, loading, unloading, sharing-mode changes, and persistence control for s390 guests.

## Important APIs/Data Structures
- `struct dcss_segment`: tracks loaded segment identity, address range, VM segment type, sharing mode, reference count, and `iomem_resource`.
- Query structures `qin64`, `qout64`, and `qrange`: DIAG 0x64 request/response formats.
- Public APIs: `segment_type()`, `segment_load()`, `segment_unload()`, `segment_modify_shared()`, `segment_save()`, `segment_warning()`.
- `dcss_diag()`: low-level wrapper around the hypervisor diagnose call.
- `query_segment_type()`: interrogates the hypervisor and normalizes segment metadata.

## Control Flow
Callers enter through `segment_load()` or related public functions. The code serializes all DCSS operations with `dcss_lock`, looks up existing segments in `dcss_list`, and either reuses a loaded segment or performs a full load via `__segment_load()`. The load path queries segment metadata, checks overlap against existing DCSS ranges and global `iomem_resource`, adds a direct mapping with `vmem_add_mapping()`, then issues the appropriate shared or nonshared hypervisor load DIAG. Unload tears down the resource, removes the mapping, and purges the segment on CPU 0 as a z/VM workaround.

## Dependencies
- z/VM-only behavior gated by `machine_is_vm()`.
- Hypervisor interaction via DIAG 0x64 and `cpcmd()`.
- Resource tree management through `request_resource()` / `release_resource()`.
- Direct-map updates through `vmem_add_mapping()` and `vmem_remove_mapping()`.
- EBCDIC conversion helpers for segment names and resource labels.

## Integration Points
- Exported to the rest of the kernel with GPL symbols for DCSS consumers.
- Shares address-space constraints with vmem/direct-map code through `arch_get_mappable_range()`.
- User-visible diagnostics use `segment_warning()` to translate low-level return codes.

## Risks
- The code assumes specific z/VM DIAG semantics and several historical quirks, including the CPU 0 purge workaround.
- Overlap/resource correctness is critical; a bad segment range or failed cleanup can poison the system resource map or direct map.
- Multiparty and mixed-type segments are only partially supported; unsupported layouts return `-EOPNOTSUPP`.

## Test/Build Signals
- Runtime availability depends on `machine_is_vm()` and successful DIAG calls, not just compilation.
- The exported API surface is a strong integration signal for other subsystems using DCSS.
- Logging around load/reload failures and sharing-mode transitions provides the main operational validation.
