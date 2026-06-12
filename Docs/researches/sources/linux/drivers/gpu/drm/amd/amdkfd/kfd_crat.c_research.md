# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_crat.c

## Purpose

`kfd_crat.c` parses ACPI or virtual CRAT images into KFD topology devices and creates virtual CRAT images when firmware does not provide a usable table. It also supplies GPU cache-description tables for many ASIC/IP versions and builds CPU/GPU memory and IO-link affinity records that userspace topology consumers can inspect through KFD topology.

## Important APIs/Data Structures

- Static `struct kfd_gpu_cache_info` arrays describe cache size, level, line size, type flags, and CU-sharing counts for known ASIC families and GC IP versions.
- `get_and_inc_gpu_processor_id()` assigns synthetic GPU processor-id ranges for virtual dGPU CRAT compute units.
- `kfd_parse_crat_table()` creates `kfd_topology_device` entries and parses enabled CRAT subtype records into topology properties.
- Subtype parsers include `kfd_parse_subtype_cu`, `kfd_parse_subtype_mem`, `kfd_parse_subtype_cache`, and `kfd_parse_subtype_iolink`.
- `kfd_get_gpu_cache_info()` selects static cache info or fills dynamic cache info from `adev->gfx.config`.
- Virtual CRAT creation is exposed by `kfd_create_crat_image_virtual()` and freed by `kfd_destroy_crat_image()`.
- CPU VCRAT helpers fill compute-unit, memory, and CPU-to-CPU IO-link records for online NUMA nodes.
- GPU VCRAT helpers fill compute-unit, FB memory, GPU-to-CPU IO links, and XGMI GPU-to-GPU links.

## Control Flow

CRAT parsing starts by validating a non-null image and empty output list, reading `num_domains` and `length` from the CRAT header, creating one `kfd_topology_device` per domain, copying OEM metadata, then walking subtype records after the header until the image length is exhausted. Enabled subtypes are dispatched by type. Compute-unit records populate CPU or GPU node fields based on flags. Memory records choose system, private FB, or public FB heap type, aggregate equivalent memory banks, and append `kfd_mem_properties`. Cache records map processor ids to a topology device using CPU core or SIMD ranges, then append `kfd_cache_properties`. IO-link records append `kfd_iolink_properties`, derive weights from PCIe, XGMI, or NUMA distance, and duplicate reverse links for bidirectional entries.

Cache-info selection first switches on legacy `asic_type`, then on `KFD_GC_VERSION`. Known parts use static arrays; newer IP discovery paths fill cache data dynamically from `amdgpu_gfx_config`. Some GC11 and newer paths hard-code missing cache-line sizes. Unknown parts fall back to dummy cache info and warn.

Virtual CPU CRAT creation allocates enough space for each online NUMA node, writes a CRAT header, copies OEM data from ACPI DSDT if present, then emits compute-unit, memory, and x86 CPU-to-CPU IO-link records per NUMA node. Virtual GPU CRAT creation uses a fixed 4-page buffer, emits one GPU compute-unit record from `amdgpu_cu_info`/`amdgpu_gfx_config`, emits memory affinity based on large-BAR/private/public VRAM visibility, emits a direct GPU-to-CPU IO link using PCIe or XGMI properties, and emits GPU-to-GPU XGMI links to already processed peers in the same hive.

## Dependencies

The file depends on ACPI table access, PCI/NUMA helpers, Linux CPU/node masks, KFD topology allocation/release helpers, and amdgpu device state. GPU link creation calls into amdgpu XGMI and amdgpu KFD helpers for bandwidth, PCIe bandwidth, hive sharing, and local-memory information. It shares CRAT structure definitions with `kfd_crat.h` and topology constants through `kfd_topology.h`.

## Integration Points

- Topology setup calls `kfd_parse_crat_table()` to convert CRAT images into the KFD topology-device list.
- Device discovery can call `kfd_create_crat_image_virtual()` when ACPI CRAT is absent or a dGPU requires synthesized topology.
- Cache selection integrates with topology node properties and user-visible cache metadata.
- IO-link records influence userspace distance/bandwidth decisions for CPU-GPU and GPU-GPU placement.
- `kfd_dev_is_large_bar()` from `kfd_chardev.c` affects whether GPU memory and GPU-to-CPU links are public/bidirectional.

## Risks

- CRAT parsing assumes compute-unit entries are parsed before cache entries so cache processor ids can be mapped; malformed or reordered CRAT data may lose cache associations.
- The subtype walking loop trusts subtype `length`; zero or corrupted lengths could cause bad parsing behavior if upstream validation is absent.
- Static cache tables must stay synchronized with hardware generations; the dummy fallback is explicitly temporary.
- Virtual GPU CRAT uses a fixed `VCRAT_SIZE_FOR_GPU`; the helpers decrement `avail_size`, but future extra link/cache records could exceed assumptions.
- Proximity-domain and NUMA-node mapping combines ACPI SRAT, PCI node data, and fallback node zero; bad firmware can produce misleading topology.
- Bidirectional IO-link duplication mutates the destination topology device and assumes it already exists.

## Test/Build Signals

- Build coverage should include `CONFIG_X86_64`, `CONFIG_ACPI_NUMA`, and non-NUMA/non-x86 variants because CPU IO-link and SRAT discovery are conditional.
- Parser tests should feed minimal CRAT images with CU, memory, cache, TLB, CCOMPUTE, IO-link, unknown subtype, disabled subtype, and multiple memory banks.
- VCRAT tests should validate CPU-only and GPU-only creation sizes, header lengths, entry counts, proximity domains, and `kvfree` cleanup.
- Hardware/topology smoke tests should compare user-visible CPU/GPU memory heaps, cache counts, and IO-link weights against expected large-BAR, PCIe, and XGMI configurations.
- Cache-info tests should cover legacy ASIC tables, dynamic IP-discovery paths, MALL/L3 presence, and dummy fallback warning behavior.
