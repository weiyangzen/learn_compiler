# Research: sources/linux/sound/soc/intel/avs/ptl.c

## Purpose
`ptl.c` provides Panther Lake platform-specific DSP operations for AVS. It adapts the MTL/ACE-style power sequence to PTL power-control registers and publishes a `struct avs_dsp_ops` table that reuses most MTL/LNL/ICL/APL helpers.

## Important APIs/data structures
- `avs_ptl_dsp_ops` is the exported platform operation table.
- Local helpers `avs_ptl_core_power_on()`, `avs_ptl_core_power_off()`, and `avs_ptl_core_power()` implement main-core power transitions.
- The ops table references external helpers: `avs_mtl_core_reset`, `avs_lnl_core_stall`, `avs_mtl_dsp_interrupt`, `avs_mtl_interrupt_control`, HDA load/transfer helpers, ICL log/D0ix helpers, and APL coredump/log-status helpers.

## Control flow
- Power-on sets DSP domain SPA in `MTL_REG_HfDSSCS`, polls CPA, prevents power gating through `MTL_REG_HfPWRCTL2`, polls `MTL_REG_HfPWRSTS2`, and assigns ownership to HOST.
- Power-off clears `MTL_REG_HfPWRCTL2` prevent-power-gating, powers down the DSP domain, and polls CPA low.
- `avs_ptl_core_power()` masks to `AVS_MAIN_CORE_MASK` and routes to the on/off helper.
- All other runtime flow is delegated through the operation table.

## Dependencies
- Uses shared AVS device definitions, debug/register helpers, and tracepoints.
- Reuses MTL register naming for shared ACE register blocks but changes the power-control register pair to the `2` variant.
- Requires external platform helper symbols from other AVS files in the same driver family.

## Integration points
- Platform PCI/device matching selects `avs_ptl_dsp_ops` to bind generic AVS boot, IPC, logging, PM, and coredump logic to PTL hardware.
- Reuses MTL IPC interrupt code, so PTL firmware communication follows the same HfIPC flow.
- Reuses LNL stall and ICL/APL log/PM helpers, making this file a platform-composition layer rather than a full implementation.

## Risks
- PTL depends on a precise mix of helper functions from several generations; incompatible register assumptions in reused helpers can break only this platform.
- Only the main core is power-managed here; future multi-core support would need new masking and register logic.
- Power-gating status polling uses `HfPWRSTS2`, so using the MTL `HfPWRSTS` path by mistake would cause boot or resume failures.

## Test/build signals
- Build coverage must include all referenced external helper symbols.
- PTL hardware boot/resume should show successful DSP domain power-up, ownership assignment, IPC interrupts, firmware load, logging, and D0ix transitions.
- Tracepoint output should distinguish PTL power and power-gating operations even though the operation names mirror MTL.
