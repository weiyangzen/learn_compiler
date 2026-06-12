# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_isp.h

## Purpose
`amdgpu_isp.h` defines the AMDGPU-side ISP state and callback contract. It exposes ISP IP block versions and records the resources, firmware, platform data, and power-domain state needed to integrate ISP hardware with AMDGPU and an external ISP/V4L2 device.

## Important APIs/Data Structures
- `ISP_REGS_OFFSET_END` defines the end of the ISP register aperture.
- `struct isp_funcs` provides hardware lifecycle callbacks: `hw_init`, `hw_fini`, `hw_suspend`, and `hw_resume`.
- `struct amdgpu_isp` stores parent device, owning `amdgpu_device`, callback table, MFD cell, resources, platform data, harvest configuration, firmware pointer, and generic PM domain.
- `isp_v4_1_0_ip_block` and `isp_v4_1_1_ip_block` are external IP block version declarations.

## Control Flow
The header has no executable control flow. The C implementation fills `amdgpu_isp.funcs` during early init based on discovered ISP IP version. Subsequent AMDGPU IP lifecycle callbacks use these function pointers to manage ISP hardware.

## Dependencies
It includes `<drm/amd/isp.h>` for ISP platform data and `<linux/pm_domain.h>` for `generic_pm_domain`. It relies on the broader AMDGPU type namespace for `struct amdgpu_device` and `struct amdgpu_ip_block_version`, typically provided through includers.

## Integration Points
The structure is embedded in `struct amdgpu_device` and is used by the ISP IP block implementation, firmware loading path, MFD/platform device setup, and exported buffer allocation helpers. Version declarations are consumed by ASIC discovery code that adds IP blocks.

## Risks
The callback table is optional at type level but required by runtime wrappers; missing callbacks return `-ENODEV`. Resource pointers are raw and require external lifetime management. The PM domain is stored here, but policy is implemented elsewhere, so changes to ISP power sequencing must align with both DRM and platform-device expectations.

## Test/Build Signals
Compile coverage should catch mismatches with `drm/amd/isp.h` and PM-domain definitions. Runtime coverage should validate both declared IP block versions, resource registration, firmware pointer lifetime, and callback availability before lifecycle operations.
