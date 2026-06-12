# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_baco.c

## Purpose
`vega20_baco.c` implements Vega20 BACO/BAMACO support helpers. It checks platform and strap support, reports whether the ASIC is inside or outside BACO, sends SMU messages to enter or exit BACO, clears BIOS scratch registers on exit, and applies a VDCI flush workaround.

## Important APIs/data structures
- `clean_baco_tbl` is a small SOC15 BACO command table that writes zero to `mmBIOS_SCRATCH_6` and `mmBIOS_SCRATCH_7`.
- `vega20_get_bamaco_support()` checks generic BACO platform capability, a raw register bit at `0x17569`, and the NBIF `RCC_BIF_STRAP0__STRAP_PX_CAPABLE_MASK` strap before returning `BACO_SUPPORT`.
- `vega20_baco_get_state()` reads `mmBACO_CNTL` and maps `BACO_CNTL__BACO_MODE_MASK` to `BACO_STATE_IN` or `BACO_STATE_OUT`.
- `vega20_baco_set_state()` transitions into BACO with `PPSMC_MSG_EnterBaco` and out with `PPSMC_MSG_ExitBaco`, avoiding redundant transitions.
- `vega20_baco_apply_vdci_flush_workaround()` sets the PPTable driver address and sends `PPSMC_MSG_BacoWorkAroundFlushVDCI`.

## Control flow
- Support detection first requires `PHM_PlatformCaps_BACO`; if absent, it returns no support. If present, it checks hardware capability and PX strap state.
- State reads are direct NBIF register reads.
- State changes first query current state. Entering BACO uses a different SMU parameter depending on whether RAS context exists and RAS is enabled; without RAS it also sets bit 31 in `mmTHM_BACO_CNTL` before entering.
- Exiting BACO sends the exit message and then programs `clean_baco_tbl` through `soc15_baco_program_registers()`.
- The VDCI workaround first calls `vega20_set_pptable_driver_address()` and only sends the workaround message if address setup succeeds.

## Dependencies
- Depends on `amdgpu.h`, `soc15.h`, `soc15_hw_ip.h`, and `soc15_common.h` for device and register access.
- Depends on Vega20-specific register and SMU definitions from `vega20_inc.h`, `vega20_ppsmc.h`, and `vega20_smumgr.h`.
- Depends on `vega20_baco.h` and `common_baco.h` for declarations, BACO states, support constants, and command-table structures.
- Depends on `amdgpu_ras.h` for RAS context checks that influence BACO enter behavior.

## Integration points
- The functions are declared in `vega20_baco.h` for use by the Vega20 hardware-manager function table or related power-management code.
- Uses generic platform capability bits from `hwmgr->platform_descriptor.platformCaps`.
- Uses SMU message transport shared with the rest of PowerPlay.
- Uses common SOC15 BACO register programming for post-exit cleanup.

## Risks
- The raw `RREG32(0x17569)` capability check is not self-documenting and may be fragile across ASIC revisions.
- The function name `vega20_get_bamaco_support()` appears to mix BAMACO naming with BACO support return values; callers must understand the intended semantics.
- Enter-BACO behavior depends on RAS state and writes a magic bit in `THM_BACO_CNTL` for non-RAS paths.
- `soc15_baco_program_registers()` is treated as success when it returns nonzero; misunderstanding that convention could invert exit cleanup error handling.
- The code does not validate `state` against known enum values beyond handling IN and OUT, so unknown values are effectively no-ops after current-state comparison.

## Test/build signals
- Build validation should confirm all Vega20 register macros, BACO command definitions, SMU message IDs, and RAS APIs match.
- Runtime validation should verify support detection on BACO-capable and non-capable boards, state reporting before and after transitions, successful enter/exit SMU messages, and scratch register cleanup after exit.
- RAS-enabled and RAS-disabled enter paths should be tested separately because they send different SMU parameters and only one path writes `THM_BACO_CNTL`.
