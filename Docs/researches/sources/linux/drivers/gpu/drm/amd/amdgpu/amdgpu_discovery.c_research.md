# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_discovery.c

## Purpose
`amdgpu_discovery.c` loads, validates, parses, exposes, and consumes AMDGPU IP discovery data. It is the bridge between discovery binaries or table memory regions and runtime driver setup: it fills `adev->reg_offset`, `adev->ip_versions`, harvest masks, graphics/media/MALL/NPS metadata, sysfs discovery nodes, ASIC family flags, NBIO/HDP/DF/SMUIO function tables, and the ordered list of AMDGPU IP blocks to initialize.

## Important APIs and Data Structures
- Public entry points are `amdgpu_discovery_set_ip_blocks()`, `amdgpu_discovery_fini()`, `amdgpu_discovery_get_nps_info()`, and `amdgpu_discovery_dump()`.
- `hw_id_names[]` and `hw_id_map[]` translate discovery hardware IDs into readable names and AMDGPU `*_HWIP` slots.
- Discovery binary parsing uses structures from `discovery.h`, including `binary_header`, `binary_header_v2`, `table_info`, `ip_discovery_header`, `die_header`, `ip`/`ip_v4`, `harvest_table`, `gc_info_*`, `mall_info_*`, `vcn_info_*`, and `nps_info_*`.
- Sysfs modeling uses local `ip_discovery_top`, `ip_die_entry`, `ip_hw_id`, `ip_hw_instance`, and attribute wrappers to expose `/sys/.../ip_discovery/die/<die>/<hw_id>/<instance>/`.
- IP block selection references many externally defined `*_ip_block` objects and per-IP function tables such as `nbio_v*_funcs`, `hdp_v*_funcs`, `df_v*_funcs`, `smuio_v*_funcs`, and `lsdma_v*_funcs`.

## Control Flow
- `amdgpu_discovery_set_ip_blocks()` is the top-level setup path. Legacy ASICs such as Vega10, Vega12, Raven, Vega20, Arcturus, Aldebaran, and some Cyan Skillfish paths seed hard-coded register bases and versions. Most newer/default paths call `amdgpu_discovery_reg_base_init()`.
- `amdgpu_discovery_reg_base_init()` calls `amdgpu_discovery_init()`, walks dies and IP entries, validates instance and `hw_id`, converts base addresses, populates register offsets and IP versions, counts SDMA/VCN/VPE/UMC instances, and initializes masks.
- `amdgpu_discovery_init()` obtains the table memory region with `amdgpu_discovery_get_tmr_info()`, then reads either firmware via `amdgpu_discovery_read_binary_from_file()` or memory via `amdgpu_discovery_read_binary_from_mem()`. It verifies the binary signature, binary checksum, and important table signatures/checksums.
- Harvest handling runs after base parsing. It reads either per-IP harvest bits or the harvest table, applies quirks, updates VCN/JPEG/DMU/UMC/GC/SDMA/ISP masks, and adjusts counted instances.
- Optional metadata readers populate `adev->gfx.config`, `adev->gmc.mall_size`, VCN codec disable masks, and NPS memory ranges.
- After parsing, setup initializes SOC-specific config, creates sysfs nodes, derives `adev->family` and APU flags, assigns function tables, and calls `amdgpu_discovery_set_*_ip_blocks()` helpers in a deliberate order.

## Dependencies
- Depends on Linux firmware loading, sysfs/kobject/kset infrastructure, debugfs blob support, memory remapping, PCI/ACPI helpers, endian conversion helpers, and DRM logging.
- Depends on AMDGPU core types and helpers from `amdgpu.h`, `amdgpu_discovery.h`, `discovery.h`, `soc15_hw_ip.h`, and many per-IP implementation headers.
- Hardware register access uses `RREG32()`, `WREG32`-style constants, `amdgpu_device_vram_access()`, SR-IOV helpers, ACPI TMR lookup, and RAS boot status query fallback.

## Integration Points
- Feeds AMDGPU device initialization by registering common, GMC, IH, PSP, SMU, display, GC, SDMA, RAS, MM, MES, VPE, UMSCH, and ISP IP blocks with `amdgpu_device_ip_block_add()`.
- Exposes discovery data to userspace/sysadmin tooling through sysfs and to devcoredump through `amdgpu_discovery_dump()`.
- Provides NPS memory range information to GMC/memory partition consumers through `amdgpu_discovery_get_nps_info()`.
- Works with SR-IOV by using dynamic critical regions, ordering PSP before IH, and substituting virtual display IP where required.

## Risks
- Binary/table format parsing is sensitive to offsets, sizes, endian conversion, and version-specific structure layouts. A malformed or unexpected discovery blob can block initialization.
- The IP version switch tables are large and must stay synchronized with new hardware blocks; missing a case commonly returns `-EINVAL` and prevents probe.
- Sysfs tree lifetime is manually managed with nested ksets, locks, list walks, and `kobject_put()`, so partial initialization failures can expose cleanup risks.
- Harvest table interpretation changes usable engine masks; incorrect harvest data or quirks can disable valid hardware or leave bad instances enabled.
- Legacy hard-coded ASIC paths bypass much of discovery parsing, so behavior differs by `asic_type`.

## Test and Build Signals
- Build signals include successful compilation with all referenced per-IP block symbols and configuration guards such as `CONFIG_DRM_AMD_DC` and `CONFIG_DRM_AMD_ISP`.
- Probe-time signals include logs for invalid binary signature/checksum, invalid table signatures, unsupported IP versions, and `discovery failed`.
- Runtime inspection signals include `/sys/.../ip_discovery` contents, devcoredump output from `amdgpu_discovery_dump()`, and correct population of `adev->ip_versions`, `reg_offset`, harvest masks, and IP block list.
- Hardware coverage should include legacy firmware-backed ASICs, memory-backed discovery blobs, SR-IOV VF cases, APUs, and newer GC 12.x paths because they exercise different branches.
