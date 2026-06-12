# Research: sources/linux/sound/soc/intel/avs/mtl.c

## Purpose
`mtl.c` implements Meteor Lake/ACE 1.x DSP core power, stall, IPC interrupt, and interrupt-enable helpers for the AVS driver. It maps the generic AVS DSP operation model onto MTL host fabric, power-control, DSP-control, and HfIPC registers.

## Important APIs/data structures
- `avs_mtl_core_power()` exposes main-core power on/off through a generic `core_mask, power` interface.
- `avs_mtl_core_reset()` is a no-op because the platform has no logical equivalent for the older reset operation.
- `avs_mtl_core_stall()` toggles DSP run/stall state through `MTL_REG_DSPCCTL`.
- `avs_mtl_dsp_interrupt()` handles MTL IPC interrupt status.
- `avs_mtl_interrupt_control()` enables or disables DWICTL and HfIPC interrupt bits.
- Register constants in this file complement shared register definitions from `registers.h`.

## Control flow
- Power-on sets the DSP domain SPA bit, polls CPA, prevents high-power DSP domain power gating, polls the power-gating status bit, and assigns DSP ownership to HOST.
- Power-off clears the prevent-power-gating bit, clears domain SPA, and polls CPA low.
- Stall/un-stall masks operations to `AVS_MAIN_CORE_MASK`, logs the previous state through tracepoints, writes `MTL_DSPCCTL_SPA`, and polls `MTL_DSPCCTL_CPA`.
- The interrupt handler reads DWICTL final status, dispatches IPC handling when the IPC bit is set, and otherwise returns `IRQ_NONE`.
- IPC handling temporarily disables DONE/BUSY interrupt control, completes host-request acknowledgements, processes DSP responses with `avs_dsp_process_response()`, acknowledges HfIPC registers, and re-enables control bits.

## Dependencies
- Depends on `avs.h` for device context, IPC completion, DSP response processing, and platform spec offsets.
- Depends on `registers.h` for SRAM/ADSP access helpers and shared bit definitions.
- Depends on `trace.h` for `trace_avs_dsp_core_op()`.
- Uses HD-audio extension types and kernel IRQ return values.

## Integration points
- Platform specs select these functions through `struct avs_dsp_ops` in adjacent platform files.
- IPC send paths rely on `done_completion` being completed when firmware acknowledges host requests.
- Power/stall helpers are used during firmware boot, shutdown, runtime PM, and recovery flows.
- Shared MTL interrupt helpers are reused by newer platform operation tables such as PTL.

## Risks
- Register ordering is hardware-sensitive; enabling interrupts too early or acknowledging bits in the wrong order can lose IPC responses.
- Only the main core is supported; additional cores in `core_mask` are silently masked out.
- Power-gating status polling assumes HOST is the controlling actor for these bits; comments note no status polling in one off path for shared ownership reasons.
- `UINT_MAX` register reads are treated as invalid in stall/interrupt paths, so bus access failures can be hidden as no-op behavior.

## Test/build signals
- Build coverage requires platform code that references `avs_mtl_*` symbols.
- Runtime boot should show successful domain power-on, stall release, firmware IPC completion, and handled IPC interrupts.
- Tracepoints `avs_dsp_core_op` should show power, power-gating, and stall transitions.
- Hardware validation should include suspend/resume and firmware notification traffic because those stress interrupt re-enable ordering.
