# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h

## Purpose
`amdgpu.h` is the central AMDGPU driver contract header. It gathers subsystem headers, declares global module parameters, defines core device state, reset and initialization enums, helper macros, register access wrappers, and public prototypes used across the AMDGPU driver.

## Important APIs/Data Structures
- Global module parameters include display, VM, GART/GTT/VRAM, DPM, DC, RAS, MES, user queue, recovery, SmartShift, and debug controls.
- `struct amdgpu_device` is the primary driver object and contains PCI/DRM state, ASIC metadata, BIOS data, MMIO/doorbell state, memory managers, display, rings, IRQs, power, IP block instances, firmware, PSP, GFX/SDMA/VCN/JPEG/VPE/UMC/MCA/ACA/CPER state, reset state, RAS state, debug flags, isolation, XCP, UMA, and KFD state.
- Reset-related definitions include `enum amd_reset_method`, reset bit masks, `struct amdgpu_pcie_reset_ctx`, and init-level types.
- Function tables include `struct amdgpu_asic_funcs`, `struct amdgpu_mqd`, and many included subsystem function tables.
- Register helpers include `RREG32`, `WREG32`, PCIE/SMC/UVD/DIDT/audio endpoint accessors, field set/get macros, BIOS byte/word/dword macros, and ASIC callback wrappers.
- Public prototypes cover device lifecycle, reset/recovery, BIOS access, IOCTLs, KMS, ACPI integration, PCI error recovery, clock/power gating, writeback, and GPU instance registration.

## Control Flow
As a header, it does not implement long control-flow paths. It shapes control flow by exposing inline helpers and macros. Register macros route reads and writes through AMDGPU device access functions. ASIC wrappers dispatch through `adev->asic_funcs`. Inline capability helpers inspect fields such as `aid_mask`, `gmc.tmz_enabled`, timeout settings, and PCI bus status.

## Dependencies
The header depends on Linux core headers, DRM/TTM/GEM/ioctl headers, KFD interface headers, AMD shared power/display interfaces, and many AMDGPU subsystem headers. Optional sections depend on `CONFIG_DRM_AMD_ISP`, `CONFIG_ACPI`, `CONFIG_SUSPEND`, `CONFIG_VGA_SWITCHEROO`, `CONFIG_HSA_AMD`, and related Kconfig symbols.

## Integration Points
Almost every listed C file includes or depends on this header. `aldebaran.c` uses reset enums, device fields, IP block helpers, and ASIC function wrappers. `amdgpu_aca.c` stores state in `adev->aca`. `amdgpu_acp.c` stores audio state in `adev->acp`. `amdgpu_acpi.c` implements prototypes declared here. `amdgpu_afmt.c` implements `amdgpu_afmt_acr()`. `amdgpu_amdkfd.c` consumes KFD fields in the tail of `struct amdgpu_device`.

## Risks
- `struct amdgpu_device` is a high-blast-radius structure; layout, lifetime, or conditional-field changes affect many subsystems.
- Macro-heavy register access can hide side effects and requires an in-scope `adev`.
- Optional compile sections must match object inclusion in the Makefile and Kconfig.
- ASIC callback wrappers assume relevant `adev->asic_funcs` members are populated unless guarded.
- Because KFD is last and contains a flexible-array member, appending fields after it would be unsafe.

## Test/Build Signals
The main signal is broad AMDGPU build coverage across feature configurations. Useful compile variants include ACPI on/off, ACP on/off, HSA/KFD on/off, ISP on/off, and warning-as-error builds. Runtime signals include successful device initialization, register access, reset/recovery, ACPI notifier setup, KMS IOCTL behavior, and KFD initialization.
