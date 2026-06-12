# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c

## Purpose

This file implements MMHUB 1.7 support. It follows the same GART/VM/cache/clockgating responsibilities as MMHUB 1.0, with updates for newer register naming, optional `pdb0_bo` page-table coverage of VRAM plus GART, SDMA snoop override setup, and much larger MMHUB RAS coverage.

## Important APIs/Data Structures

- `mmhub_v1_7_funcs` exports `struct amdgpu_mmhub_funcs`.
- `mmhub_v1_7_ras` exports the MMHUB RAS block descriptor.
- `mmhub_v1_7_init()` populates `adev->vmhub[AMDGPU_MMHUB0(0)]` register offsets and spacing.
- `mmhub_v1_7_ras_fields[]`, `mmhub_v1_7_edc_cnt_regs[]`, and `mmhub_v1_7_ea_err_status_regs[]` define RAS counter/status decoding for MMEA instances.
- `mmhub_v1_7_init_snoop_override_regs()` programs SDMA snoop bits across DAGB instances.

## Control Flow

The main enable path is `mmhub_v1_7_gart_enable()`: initialize VMID0 page table registers, system aperture/default/fault registers, L1 TLB, snoop overrides, L2 cache, system domain, identity aperture disablement, VMID1-15 context ranges, and invalidation ranges. If `adev->gmc.pdb0_bo` exists, VMID0 is programmed to cover FB-to-GART space and FB/AGP apertures are disabled.

Clockgating uses medium-grain clock gating and light sleep helpers when the MMHUB IP version is supported and not SR-IOV VF. RAS query walks EDC counter registers, decodes SEC/DED fields, and adds totals to `ras_err_data`; reset writes zero to the counters. Error status query/reset separately inspects MMEA EA status registers and clears their status bits.

## Dependencies

The file depends on AMDGPU core device state, MMHUB 1.7 register offset/mask headers, `vega10_enum.h`, SOC15 access macros, RAS infrastructure, SR-IOV checks, `amdgpu_ip_version()`, and GMC/VM manager fields such as `pdb0_bo`, `translate_further`, `noretry`, `num_level`, `block_size`, and `max_pfn`.

## Integration Points

`mmhub_v1_7_funcs` plugs into GMC/MMHUB initialization and VM page-table updates. RAS ops integrate with the MMHUB RAS block. The snoop override setup affects SDMA coherency behavior. The page-table setup is shared with GART enable and external VMID programming through the exported function table.

## Risks

The `pdb0_bo` path changes aperture semantics by covering FB plus GART through VMID0 and disabling FB/AGP apertures; incorrect ranges can break memory access. RAS arrays are large and field-heavy, making register/field drift a maintenance risk. `get_clockgating()` reads clockgating state even after setting `*flags = 0` for SR-IOV VF, so callers should not assume the VF branch prevents all register access. SDMA snoop override uses a fixed five-DAGB loop and BIT15 client assumption.

## Test/Build Signals

Build success confirms the large RAS field table matches generated register headers. Runtime signals include GART enable stability, absence of VM faults after VMID programming, clockgating flags, RAS SEC/DED log messages, and EA error status warnings from `mmhub_v1_7_query_ras_error_status()`.
