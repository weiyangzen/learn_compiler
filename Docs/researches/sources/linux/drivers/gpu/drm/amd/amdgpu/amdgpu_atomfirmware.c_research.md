# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_atomfirmware.c

## Purpose
This file implements the newer atomfirmware table helpers used by Vega10 and later AMDGPU devices. It reads atomfirmware master data and command tables to derive firmware capabilities, scratch register locations, VRAM reservations, UMA carveout options, memory topology, ECC capability, clock references, GFX configuration, firmware-reserved framebuffer size, and ASIC initialization parameters.

## Important APIs/Data Structures
- Public helpers include capability checks, scratch/fb-scratch setup, integrated system info, UMC info, VRAM info, UMA carveout info, ECC/RAS/memory-training/dynamic-boot queries, clock info, GFX info, firmware-reserved FB size, and `amdgpu_atomfirmware_asic_init()`.
- Versioned unions cover firmware info v3.1-v3.5, integrated system info v1.11/v1.12/v2.1/v2.3, UMC info v3.1-v4.0, VRAM info v2.3-v3.0, VRAM module layouts v9-v11/v3.0, SMU info v3.1/v4.0, and GFX info v2.2/v2.4/v2.7/v3.0.
- `convert_atom_mem_type_to_vram_type()` centralizes ATOM memory type conversion into AMDGPU VRAM type enums, with separate APU and dGPU mappings.
- `get_index_into_master_table()` from the header is the central index calculation mechanism for atomfirmware data/command tables.

## Control Flow
- Capability and simple query functions parse the relevant data header, check supported table revision ranges, then read little-endian fields from the versioned table.
- Scratch initialization reads `bios_scratch_reg_startaddr` from firmware info, while framebuffer scratch allocation parses `vram_usagebyfirmware` v2.1 or v2.2 and reserves firmware/driver VRAM regions for SR-IOV before allocating a default or table-specified software scratch buffer.
- Integrated-system, UMC, and VRAM info functions select the correct table layout by frev/crev, derive memory channel count/width/type/vendor, and write optional out-parameters only when provided.
- UMA carveout parsing is APU-only and currently handles integrated system info v2.3, validating the option count before copying size, flags, index, and names into `amdgpu_uma_carveout_info`.
- ECC helpers inspect UMC configuration bits and update `adev->ras_default_ecc_enabled` for table versions that distinguish default ECC from ECC capability.
- Clock info collects boot clocks from firmware info, SMU core reference clock, UMC memory reference clock, and for Navi+ overrides system clock reference from GFX info.
- `amdgpu_atomfirmware_asic_init()` reads boot SCLK/MCLK, builds `asic_init_ps_allocation_v2_1`, sets engine/memory flags based on `fb_reset`, then executes the atomfirmware ASIC init command table.

## Dependencies
- Depends on `amdgpu_atom_parse_data_header()`, `amdgpu_atom_parse_cmd_header()`, and `amdgpu_atom_execute_table()` from the ATOM interpreter layer.
- Uses atomfirmware table definitions from `atomfirmware.h`, legacy ATOM constants from `atom.h`/`atombios.h`, AMDGPU memory reservation via `amdgpu_ttm_init_vram_resv()`, and MMIO scratch reads through `RREG32`.
- Integrates with SR-IOV state (`amdgpu_sriov_vf()`, dynamic critical region flag), RAS state, AMDGPU clock/GFX config, and ASIC IDs such as Navi and later.

## Integration Points
- `amdgpu_atombios_init()` calls scratch/fb-scratch setup and firmware capability caching when `adev->is_atom_fw` is true.
- Device initialization and power-management code consume default clocks, PLL references, GFX topology, memory type/width/vendor, ECC capability, RAS EEPROM address, and ASIC init execution.
- Memory-management startup consumes firmware/driver VRAM reservation requests from the firmware usage tables.
- APU platform code can consume UMA carveout options to expose or select system-memory carveout sizes.

## Risks
- Table revision handling is intentionally narrow; unsupported but present revisions return `-EINVAL` or false, which can disable features on new BIOS formats until support is added.
- Some paths use `BUG()` for unexpected Navi+ GFX table revisions, making table validation important during bring-up.
- Memory module selection uses scratch-register module IDs and variable-size module records; bad module size or count fields can misselect memory data.
- SR-IOV reservation flag interpretation differs between v2.1 and v2.2 usage tables; wrong flag handling can reserve overlapping or missing VRAM regions.
- Optional output pointers are handled in most but not all conceptual call paths; callers must still check return values before trusting partial outputs.

## Test/Build Signals
- Compile coverage needs atomfirmware-enabled ASICs and table definitions for all supported revisions.
- Runtime validation should include Vega/Navi and newer boards with firmware info v3.x, UMC v3/v4, VRAM info v2.x/v3.0, SR-IOV VF with and without dynamic critical regions, APU integrated system info v1/v2, and UMA carveout v2.3.
- Useful test signals are correct `adev->mode_info.firmware_flags`, scratch register offset, reserved VRAM regions, default SCLK/MCLK/reference clocks, VRAM type/width/vendor, ECC flags, and successful ASIC init command execution.
