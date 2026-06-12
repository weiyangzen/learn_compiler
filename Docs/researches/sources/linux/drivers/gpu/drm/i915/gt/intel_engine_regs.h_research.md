# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_regs.h

## Purpose
This header defines per-engine MMIO register offsets and bit fields for i915 command streamers. It centralizes ring control, status, context, execlist, predicate, nonprivileged MMIO, semaphore, SFC, clock-gating, and generation-specific engine register definitions.

## Important APIs/Data Structures
- Ring control/status registers: `RING_TAIL`, `RING_HEAD`, `RING_START`, `RING_CTL`, `RING_MI_MODE`, `RING_IMR/EIR/EMR/ESR`, `RING_ACTHD`, `RING_BBADDR`, and DMA/IPE registers.
- Context/execlist registers: `RING_CONTEXT_CONTROL`, `RING_ELSP`, `RING_EXECLIST_STATUS_*`, `RING_CONTEXT_STATUS_PTR`, `GEN8_RING_PDP_*`, and `RING_PP_DIR_*`.
- Power/performance and state fields: `GEN8_R_PWR_CLK_STATE`, RPCS bit fields, `RING_PSMI_CTL`, `PWRCTX_MAXCNT`, `CMD_CCTL_*`, and `BLIT_CCTL_*`.
- Platform-specific registers for predicates, force-to-nonprivileged slots, GPRs, SFC locks, and VDBOX clock gating.

## Control Flow
There is no runtime flow in the header. Register macros take an engine MMIO base and produce `_MMIO()` register descriptors used by `ENGINE_READ/WRITE` and uncore helpers.

## Dependencies
- Includes `i915_reg_defs.h` for `_MMIO()`, `REG_BIT`, `REG_GENMASK`, and field helpers.
- Depends on ring base constants defined elsewhere in the i915 register set.

## Integration Points
- Used across engine setup, reset, diagnostics, command emission, context/SSEU configuration, workarounds, and PM code.
- Field definitions are consumed by both direct MMIO programming and GPU command streams that load/store registers.

## Risks
- Wrong offsets or bit masks can directly program hardware incorrectly.
- Some register names overlap by generation or address; callers must use the correct generation guard.
- Comments document important semantic differences, such as MOCS value fields versus table indices.

## Test/Build Signals
- Compile-time macro expansion catches syntax issues but not hardware semantics.
- Runtime signals include MMIO dumps, engine reset behavior, workarounds, and GPU hang/error capture.
- New platform support should audit this header together with TLB invalidation and engine setup code.
