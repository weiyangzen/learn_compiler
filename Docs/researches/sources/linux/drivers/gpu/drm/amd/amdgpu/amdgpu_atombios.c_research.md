# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_atombios.c

## Purpose
This file implements legacy ATOM BIOS support for AMDGPU. It parses BIOS data tables for I2C/GPIO/display connector topology, clock and graphics limits, spread-spectrum and voltage data, VRAM/MC register tables, scratch register setup, firmware scratch memory, sysfs VBIOS metadata, and ATOM interpreter callbacks.

## Important APIs/Data Structures
- I2C/GPIO helpers expose `amdgpu_atombios_lookup_i2c_gpio()`, `amdgpu_atombios_i2c_init()`, `amdgpu_atombios_oem_i2c_init()`, and `amdgpu_atombios_lookup_gpio()`.
- Display topology APIs include `amdgpu_atombios_has_dce_engine_info()` and `amdgpu_atombios_get_connector_info_from_object_table()`.
- Clock/ASIC information APIs include `amdgpu_atombios_get_clock_info()`, `amdgpu_atombios_get_gfx_info()`, `amdgpu_atombios_get_vram_width()`, `amdgpu_atombios_get_asic_ss_info()`, and `amdgpu_atombios_get_clock_dividers()`.
- SI-only helpers under `CONFIG_DRM_AMDGPU_SI` cover memory PLL dividers, engine/DRAM timings, GPIO voltage objects, voltage tables, SVI2 GPIOs, default voltages, leakage voltage, and MC register table parsing.
- Runtime support APIs include scratch register helpers, `amdgpu_atombios_copy_swap()`, `amdgpu_atombios_init()`, `amdgpu_atombios_fini()`, `amdgpu_atombios_sysfs_init()`, and `amdgpu_atombios_get_data_table()`.
- Important unions mirror versioned ATOM table layouts: firmware info, GFX info, integrated system info, ASIC spread-spectrum info, PLL command arguments, voltage object info, and VRAM info.

## Control Flow
- Initialization allocates `struct card_info`, installs register callback functions for the ATOM interpreter, parses `adev->bios` into `mode_info.atom_context`, initializes its mutex, then chooses atomfirmware or legacy scratch/fb-scratch setup depending on `adev->is_atom_fw`.
- I2C and GPIO lookup parse ATOM master data headers, walk BIOS table arrays, convert little-endian register indexes and bit shifts into AMDGPU bus/GPIO records, and create DRM I2C adapters for valid entries.
- Connector discovery parses the object header, display path table, connector object table, encoder object table, and router object table. It filters unsupported TV/CV paths, adds encoders with capability records, extracts router DDC/CD mux information, looks up DDC/HPD GPIO records, adds connectors, then links encoders to connectors.
- Clock and GFX parsing reads versioned firmware/GFX tables and populates `adev->clock`, PLL constraints, firmware capability flags, power-management current clocks, and `adev->gfx.config`.
- Spread-spectrum and voltage paths inspect table format revision/content revision, walk assignment or voltage object records, and return frequency-dependent percentage/rate/mode or GPIO voltage LUT details.
- Scratch register helpers read/modify/write BIOS scratch registers to lock critical sections, report engine hangs, store backlight levels, and determine whether ASIC init is needed.
- Sysfs initialization installs read-only `vbios_version` and optional `vbios_build` attributes when an atom context exists.

## Dependencies
- Depends on the ATOM parser/executor APIs (`amdgpu_atom_parse_data_header`, `amdgpu_atom_parse_cmd_header`, `amdgpu_atom_execute_table`, `amdgpu_atom_parse`) and ATOM table definitions from `atom.h`, `atom-bits.h`, and encoder IDs.
- Uses AMDGPU display helpers to add encoders/connectors and get HPD GPIO register layout.
- Uses MMIO register access macros and BIF register definitions for scratch/register callbacks.
- Integrates with the newer atomfirmware path by calling `amdgpu_atomfirmware_*` helpers during init when `adev->is_atom_fw` is set.

## Integration Points
- Driver startup calls `amdgpu_atombios_init()` after BIOS acquisition, making the parsed ATOM context available to display, power, clock, memory, and firmware code.
- Display initialization consumes connector, encoder, HPD, DDC, and router information populated by the object table parser.
- Clock/power-management code consumes PLL limits, default SCLK/MCLK/DISPCLK, spread-spectrum data, and voltage/MC register tables.
- Firmware reservation code uses ATOM VRAM usage tables to reserve SR-IOV firmware regions or allocate a software scratch buffer.
- Sysfs exposes VBIOS metadata through the DRM device's devres-managed attribute group.

## Risks
- Most parsing trusts table sizes after the master header parse; malformed BIOS tables can still create pointer-walking and version interpretation hazards.
- Version-specific unions are easy to misuse; reading fields from the wrong frev/crev layout can corrupt clock, voltage, or topology state.
- Connector object parsing combines multiple variable-length record streams and router destination tables, so off-by-size or unsupported record handling can drop connectors or miswire HPD/DDC.
- `amdgpu_atombios_copy_swap()` has a fixed temporary array sized for small ATOM argument blocks; callers must obey the documented `num_bytes` bounds.
- Legacy PLL/MC interpreter callbacks are stubs for PLL/MC reads/writes but MMIO callbacks are live; changing callback behavior can affect ATOM command execution.

## Test/Build Signals
- Build with and without `CONFIG_DRM_AMDGPU_SI` to cover SI-only functions and prototypes.
- Runtime coverage should include legacy pre-Vega BIOS parsing, display connector enumeration, sysfs `vbios_version`/`vbios_build`, spread-spectrum queries, voltage table parsing, and ATOM command execution for clock dividers.
- Useful failure cases include missing Object_Header, unsupported table revisions, invalid connector object IDs, malformed voltage object sizes, and missing VRAM_UsageByFirmware tables.
