# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c

## Purpose
This file implements MMHUB 9.4 support, targeting two MMHUB instances separated by a fixed register offset. It programs GART/VM/TLB/cache/fault handling across both hubs, controls Arcturus clock gating, and implements MMHUB RAS error counting/status reporting.

## Important APIs/Data Structures
`mmhub_v9_4_funcs` exports the MMHUB callback table. `mmhub_v9_4_ras` exports an `amdgpu_mmhub_ras` block with `mmhub_v9_4_ras_hw_ops`. The file defines `MMHUB_NUM_INSTANCES` as 2 and uses `MMHUB_INSTANCE_REGISTER_OFFSET` to address hub 0 and hub 1. Large static RAS tables map MMEA EDC count/status registers and SEC/DED bitfields to sub-block names.

## Control Flow
`mmhub_v9_4_init()` initializes both `AMDGPU_MMHUB0(0)` and `AMDGPU_MMHUB1(0)` VM hub register offsets by adding the instance offset. `gart_enable()` loops over both hubs, programming VMID0 page tables, AGP/system/default/protection-fault apertures, TLB control, L2 cache when not SR-IOV VF, SDMA snoop override, system domain, identity aperture when allowed, VMID 1-15 configuration, and invalidation ranges. RAS query reads all EDC counters, decodes matching fields, and accumulates CE/UE counts; reset reads counters back to clear them; status query warns on selected SDP error bits.

## Dependencies
The file depends on `amdgpu.h`, `amdgpu_ras.h`, `mmhub_v9_4.h`, generated MMHUB 9.4.1 offset/mask/default headers, ATHUB 1.0 headers, `vega10_enum.h`, `soc15.h`, and `soc15_common.h`. It relies on RAS helpers such as `amdgpu_ras_is_supported`, `SOC15_REG_ENTRY`, and `SOC15_REG_ENTRY_OFFSET`.

## Integration Points
The MMHUB function table is selected by ASIC setup for 9.4 hardware. RAS registration uses `mmhub_v9_4_ras` and its hardware ops. GMC init uses `.get_fb_location` to update `adev->gmc.fb_start` and `fb_end`. Clock-gating is applied only for `CHIP_ARCTURUS`. VM invalidation uses both hub offsets via `setup_vm_pt_regs`.

## Risks
The two-instance topology and fixed `0x3000` offset are hard assumptions. `mmhub_v9_4_get_clockgating()` reads `mmATCL2_0_ATC_L2_MISC_CG` into both `data` and `data1`, then tests DAGB disable masks against `data1`, which appears suspicious because DAGB state is not read from `mmDAGB0_CNTL_MISC2`. RAS field tables are large and easy to desynchronize from generated register definitions. SR-IOV skips L2/cache/identity programming and depends on PF setup.

## Test/Build Signals
Build should validate generated 9.4.1 register/default names and RAS structures. Runtime signals include both MMHUB instances receiving VM page-table updates, correct framebuffer base/top discovery, successful GART enable/disable on Arcturus, RAS CE/UE counts reported from EDC registers, counter reset by readback, and SDP status warnings before reset when relevant.
