# Research: sources/linux/arch/x86/include/asm/uv/uv_hub.h

## Purpose
Provides the main x86 UV hub architecture interface: topology metadata, address-conversion helpers, local/global MMR accessors, blade/node/pnode translation, and per-hub NMI state definitions for SGI/HPE UV systems.

## Important APIs/Data Structures
The foundational data structures are `struct uv_gam_range_s`, `struct uv_hub_info_s`, `struct uv_cpu_info_s`, `union uvh_apicid`, `struct uv_hub_nmi_s`, and `struct uv_cpu_nmi_s`. Important helpers include UV type predicates such as `is_uv2_hub()` through `is_uv5_hub()`, address converters like `uv_soc_phys_ram_to_gpa()`, `uv_gpa_to_soc_phys_ram()`, `uv_gpa_to_gnode()`, `uv_gpa_to_pnode()`, topology mappers such as `uv_socket_to_node()`, `uv_pnode_to_socket()`, `uv_apicid_to_pnode()`, `uv_node_to_blade_id()`, `uv_cpu_to_pnode()`, and MMR accessors `uv_read/write_global_mmr32()`, `uv_read/write_global_mmr64()`, and `uv_read/write_local_mmr*()`.

## Control Flow
After UV initialization populates per-CPU `uv_cpu_info` and per-node `uv_hub_info_s`, callers use inline helpers to convert among NASID/GNODE/PNODE/socket/node/blade identifiers and to translate between socket physical, global physical, and virtual addresses. Address conversion often flows through the GAM range table via `uv_gam_range()`, which linearly searches the configured ranges and `BUG()`s if the address is unmapped. MMR access then routes to either local, 32-bit global, or 64-bit global windows based on hub generation and target scope.

## Dependencies
The file depends on NUMA, percpu, timers, MMIO helpers, generic topology, `asm/uv/uv.h`, `asm/uv/uv_mmrs.h`, `asm/uv/bios.h`, IRQ-vector definitions, and I/O APIC support. It is only active on `CONFIG_X86_64`.

## Integration Points
This header is the central integration surface for all UV-specific x86 code: boot-time topology discovery, NUMA/blade mapping, global MMR programming, NMI handling, TSC sync interpretation, and hardware locality queries all rely on it. Other UV headers provide narrower BIOS and IRQ pieces around this core hub model.

## Risks
The API operates directly on platform address-translation and MMIO rules, so incorrect hub metadata or conversion logic can redirect memory or register accesses to the wrong blade. The hard failure in `uv_gam_range()` also shows that the code assumes the GAM table is complete and trustworthy; if firmware data are wrong, seemingly simple address conversions can crash the kernel. The many UV-generation branches and remap rules further increase the chance of generation-specific regressions.

## Test/Build Signals
Build signals include `CONFIG_X86_64` and the presence of UV MMR definitions and BIOS support. Runtime validation requires actual UV hardware behavior: correct blade/node/pnode mappings, successful MMR reads and writes, coherent GPA translations, working NMI bookkeeping, and valid TSC sync status extracted from the scratch MMRs.
