# Research: sources/linux/arch/riscv/kernel/cacheinfo.c

## Purpose
Provides RISC-V cache topology helpers for the generic cacheinfo layer. It exposes cache size/geometry queries and populates per-CPU cache leaves from ACPI or device tree data.

## Important APIs/Data Structures
- `riscv_set_cacheinfo_ops()` installs optional vendor/platform hooks via `struct riscv_cacheinfo_ops`.
- `cache_get_priv_group()` delegates private sysfs attributes to those hooks.
- `get_cache_size()` and `get_cache_geometry()` query cache leaves by level/type.
- `populate_cache_leaves()` and `init_cache_level()` fill `struct cpu_cacheinfo` and `struct cacheinfo`.

## Control Flow
At init, generic cacheinfo calls `init_cache_level()` and `populate_cache_leaves()` per CPU. On ACPI systems, the code asks firmware for level counts and creates unified or split leaves. On DT systems, it walks the CPU node and subsequent cache nodes, infers leaf type from cache-size properties, and fills the preallocated `info_list`. Runtime helper queries scan the current CPU’s leaf array and return size or a packed associativity/line-size geometry value.

## Dependencies
Uses ACPI helpers, OF helpers, generic CPU cacheinfo storage, and the architecture-private cacheinfo ops interface.

## Integration Points
Connects firmware topology data to generic cache sysfs/UABI exposure. Optional `riscv_cacheinfo_ops` lets vendor code attach extra per-leaf attributes without changing the generic path.

## Risks
- The file knowingly uses `raw_smp_processor_id()` and assumes a homogeneous UABI view of the cache hierarchy; heterogeneous cache topologies may be represented inaccurately.
- DT parsing stops on malformed or out-of-order cache nodes, so partial firmware descriptions can silently truncate visibility.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL(riscv_set_cacheinfo_ops)` shows intended reuse by other architecture code.
- Build/runtime paths differ by `acpi_disabled`, so both ACPI and DT boots are relevant validation signals.
