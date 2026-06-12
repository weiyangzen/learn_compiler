# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_3_0_0_sh_mask.h

## Purpose

This header provides the bitfield contract for AMD GPU ATHUB 3.0.0 registers. For each covered register field, it defines a `__SHIFT` macro and a matching `_MASK` macro so driver code can compose, extract, and update register values without embedding raw bit positions.

The file is declarative and generated-style. It contains the AMD license block, include guard `_athub_3_0_0_SH_MASK_HEADER`, address-block comments, register comments, and shift/mask preprocessor constants. It has no functions, storage, or runtime behavior.

## Important APIs/Data Structures

The public interface is the collection of field macros:

- Each field uses the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The file covers 112 register groups, with 551 shift macros and 554 mask macros.
- `athub_xpbdec` fields cover XPB routing apertures, destination maps, CLG configuration, lane/grouping extra comparators and masks, write-combine buffer status, host and P2P BAR setup, peer system BARs, clock gating, interface configuration/status, pipe status, sub-control resets and stalls, sticky status, performance knobs, and GFX/MM/GUS matching.
- `athub_rpbdec` fields cover pass-password overrides, block-level overrides, tag configuration, arbitration, BIF controls, ATHUB misc/power state, SDP and NBIF/DF port controls, deinterleave/combine behavior, virtual-channel switching, performance counters, and ATS controls.
- Indexed register families share repeated field layouts, such as `XPB_RTR_SRC_APRTR0` through `13`, `XPB_RTR_DEST_MAP0` through `13`, `XPB_CLG_CFG0` through `7`, `XPB_P2P_BAR0` through `7`, `XPB_PEER_SYS_BAR0` through `13`, and `RPB_PERFCOUNTER0_CFG` through `3`.

## Control Flow

There is no runtime control flow. The preprocessor includes the file once through its guard, and consumers expand macros into constant expressions.

The logical structure follows the register map:

1. XPB source apertures define `BASE_ADDR` fields.
2. XPB destination maps define routing fields such as `NMR`, `DEST_OFFSET`, `DEST_SEL`, `DEST_SEL_RPB`, `SIDE_OK`, and `APRTR_SIZE`.
3. XPB configuration and status registers define CLG, BAR, peer BAR, clock, interface, pipe, reset/stall, sticky, and match fields.
4. RPB registers define flow-control policy, request/response overrides, arbitration, BIF, power, SDP, performance, and ATS fields.

Driver code typically uses these macros by masking and shifting C integer values before writing a register offset from the companion offset header.

## Dependencies

This header has no direct `#include` dependencies and uses only preprocessor constants. Its practical dependencies are:

- The matching ATHUB 3.0.0 offset header that names the registers addressed by these field macros.
- AMDGPU register-access helpers or local bitfield helpers that apply `FIELD_MASK` and `FIELD__SHIFT` constants.
- ASIC-specific code that knows which fields are safe to program during initialization, reset, power management, virtualization, routing, or diagnostics.
- The generated hardware register database that supplies the field positions and masks.

## Integration Points

The integration surface is broad because this header describes how ATHUB 3.0.0 registers are packed:

- Routing setup uses the aperture and destination-map fields to encode base addresses, destination offsets, target selection, RPB routing, sideband permission, and aperture size.
- CLG and unit matching setup uses `XPB_CLG_CFG*`, `XPB_CLG_EXTRA*`, `XPB_CLG_*_MATCH`, and mask fields to select write-combine buffers and match GFX/MM/GUS request identities.
- P2P and peer BAR paths use BAR validity, system BAR, host flush, address, compression, snoop, ATC translation, and delta fields.
- Clock/power and status code uses `XPB_CLK_GAT`, `ATHUB_MISC_CNTL`, `ATHUB_MEM_POWER_LS`, sticky bits, pipe status, and busy/status masks.
- RPB scheduling and flow-control code uses pass password, block level, tag, arbitration, BIF, SDP credit, virtual-channel, and ATS control fields.
- Performance monitoring uses `RPB_PERF_COUNTER_CNTL`, `RPB_PERFCOUNTER*_CFG`, result control, high/low counter, and status masks.

## Risks

- A wrong shift or mask can corrupt adjacent fields even when the register offset is correct, making failures difficult to trace.
- Repeated families use similar but not always globally reusable layouts. Code should not apply one family's macros to another register name even when fields appear conceptually related.
- Some fields are full-register masks, such as sticky bits and counter values. Read/modify/write code must avoid accidentally clearing write-one-to-clear or status-only bits.
- Reserved fields are explicitly exposed in several registers. Consumers should preserve reserved bits unless hardware documentation or generated init tables say otherwise.
- This header is tied to ATHUB 3.0.0. Later ATHUB versions may rename, split, add, or reorder related fields, so shared code needs generation-specific guards.
- The `L` suffix on mask constants relies on normal C integer conversion behavior. Callers should keep register values in appropriately sized unsigned types to avoid sign or width surprises.

## Test/Build Signals

- Build signal: AMDGPU code using ATHUB 3.0.0 field macros compiles without missing macro, duplicate macro, or type-width warnings around register composition.
- Static signal: generated consistency tooling, if available, should verify each mask corresponds to the intended shift and field width from the hardware register database.
- Runtime signal: initialization and reset paths successfully program ATHUB routing, CLG, BAR, RPB, power, and ATS fields on matching hardware.
- Diagnostic signal: decoded XPB status/sticky values, ATHUB busy bits, and RPB performance counters behave consistently with hardware activity.
- Regression signal: bitfield changes should be tested with real or emulated MMIO sequences that perform read/modify/write operations, because compile success alone cannot prove the masks preserve neighboring fields.
