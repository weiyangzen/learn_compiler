# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu9_baco.c

## Purpose

This file provides SMU9 BACO support probing and state reporting. It checks whether BACO/BAMACO is supported on the current platform and reads the current BACO in/out state from SOC15 NBIF registers.

## Important APIs/Data Structures

- `smu9_get_bamaco_support(struct pp_hwmgr *hwmgr)` returns `BACO_SUPPORT` when platform caps and hardware strap checks indicate support, otherwise zero.
- `smu9_baco_get_state(struct pp_hwmgr *hwmgr, enum BACO_STATE *state)` reads `mmBACO_CNTL` and maps the `BACO_MODE` bit to `BACO_STATE_IN` or `BACO_STATE_OUT`.
- `struct pp_hwmgr` supplies platform caps and the `amdgpu_device` pointer.
- `enum BACO_STATE` and `BACO_SUPPORT` come from the common BACO interface included through the matching header.

## Control Flow

- Support probing first checks `PHM_PlatformCaps_BACO`. If the platform descriptor does not enable BACO, the function returns zero without touching hardware.
- It writes `0xFFF0003B` to register `0x12074`, reads `0x12075`, and only continues if the read value is `0x1`.
- It then reads SOC15 NBIF `mmRCC_BIF_STRAP0` and checks `STRAP_PX_CAPABLE`. If set, the function reports BACO support.
- State probing is a single register read from `mmBACO_CNTL`; set `BACO_MODE` means already in BACO, otherwise out.

## Dependencies

- The file depends on AMDGPU and SOC15 register helpers through `amdgpu.h`, `soc15.h`, `soc15_hw_ip.h`, `vega10_ip_offset.h`, `soc15_common.h`, and `vega10_inc.h`.
- It uses `phm_cap_enabled` on PowerPlay platform caps and SOC15 access macros `RREG32_SOC15`, `RREG32`, and `WREG32`.
- BACO enums and function declarations come from `smu9_baco.h` and `common_baco.h`.

## Integration Points

- ASIC-specific BACO manager code can use `smu9_get_bamaco_support` before exposing or executing BACO transitions.
- Common BACO state-machine code can call `smu9_baco_get_state` to avoid redundant enter/exit operations.
- The functions operate directly on `hwmgr->adev`, so they integrate with the AMDGPU device register-access layer rather than CGS.

## Risks

- The support probe uses literal register addresses `0x12074` and `0x12075`. Without named definitions, platform compatibility is harder to audit.
- Returning zero for both unsupported hardware and failed strap condition gives callers no distinction between disabled platform caps and hardware probe mismatch.
- `smu9_baco_get_state` assumes the caller passes a valid `state` pointer; there is no null check.
- Register reads during inappropriate power states could report stale or inaccessible data depending on the broader BACO lifecycle.

## Test/Build Signals

- Build signal: SOC15 NBIF register definitions and BACO bit masks must be available.
- Support signal: platforms with BACO cap disabled should return zero without MMIO probing; PX-capable BACO platforms should return `BACO_SUPPORT`.
- State signal: toggling BACO through a higher-level path should change `mmBACO_CNTL.BACO_MODE` and therefore the enum reported by `smu9_baco_get_state`.
