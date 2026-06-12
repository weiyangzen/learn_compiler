# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_9_0_sh_mask.h

## Purpose

This header defines shift and mask constants for SMUIO 9.0 register fields. It complements `smuio_9_0_offset.h`: the offset header identifies registers, while this file identifies bit fields within those registers.

The covered register set is focused on ROM access, ROM clock gating, ROM software command/data handling, and two SVI-related telemetry/current-VID fields.

## Important APIs/Data Structures

- Header guard: `_smuio_9_0_SH_MASK_HEADER`.
- Field macros use `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `ROM_CNTL` exposes `CLOCK_GATING_EN`.
- `ROM_STATUS` exposes `ROM_BUSY`.
- `CGTT_ROM_CLK_CTRL0` exposes clock gating timing and override fields: `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_OVERRIDE1`, and `SOFT_OVERRIDE0`.
- `ROM_INDEX`, `ROM_DATA`, and `ROM_START` expose index/data/start fields. In this generation the index and start masks are 24-bit (`0x00FFFFFFL`), while data is full-width.
- `ROM_SW_CNTL` exposes `DATA_SIZE`, `COMMAND_SIZE`, and `ROM_SW_RETURN_DATA_ENABLE`.
- `ROM_SW_STATUS` exposes `ROM_SW_DONE`.
- `ROM_SW_COMMAND` splits an 8-bit instruction field from an address field occupying the upper 24 bits.
- `ROM_SW_DATA_1` through `ROM_SW_DATA_64` each expose a full-width `ROM_SW_DATA` field.
- `SMUSVI0_PLANE0_CURRENTVID` exposes `CURRENT_SVI0_PLANE0_VID` in bits 31:24.
- `SMUSVI0_TEL_PLANE0` exposes `SVI0_PLANE0_VDDCOR` in bits 24:16 with a 9-bit mask.

There are no executable APIs, structs, or enums.

## Control Flow

The header has no runtime control flow. Driver code uses these constants in register manipulation expressions. A typical ROM operation would use offsets from the companion header, set or read fields from `ROM_CNTL`, `ROM_INDEX`, `ROM_START`, or `ROM_SW_COMMAND`, poll `ROM_STATUS__ROM_BUSY_MASK` or `ROM_SW_STATUS__ROM_SW_DONE_MASK`, and transfer payload words through `ROM_SW_DATA_*`.

For SVI fields, consumers read the containing register and apply the relevant mask and shift to obtain the voltage identifier or telemetry value.

## Dependencies

There are no direct include dependencies. This file depends on consumers pairing it with SMUIO 9.0 offsets, not offsets from another SMUIO revision. It also assumes 32-bit register values and the AMDGPU convention of using generated mask/shift constants for field manipulation.

## Integration Points

The ROM field definitions integrate with firmware or VBIOS access logic by providing the field layout for control, status, command, and data-window registers. Clock gating fields integrate with power-management or low-level initialization code that controls ROM clock behavior.

The SVI fields integrate SMUIO with voltage telemetry paths, allowing consumers to decode the current SVI0 plane 0 VID and VDDCOR telemetry value.

## Risks

- Field layouts differ from later SMUIO generations. For example, SMUIO 15.0.8 has wider ROM index/start masks and additional ROM control fields, so reuse across generations is unsafe.
- `ROM_SW_DATA_*` fields are all full-width and repeated. Loops over the 64-word payload window need correct bounds and the correct starting offset from the offset header.
- Polling or clearing semantics are not represented by masks. Code must know whether a field is status-only, write-one-to-clear, or configuration from external hardware documentation or existing consumers.
- The SVI masks expose encoded hardware values, not normalized voltages. Interpretation requires platform-specific conversion logic outside this header.

## Test/Build Signals

Compilation verifies that consumers can resolve expected SMUIO 9.0 mask/shift macro names. Runtime signals include successful ROM busy/done polling, correct ROM software command payload transfer, clock-gating configuration that does not break ROM access, and plausible decoded SVI VID/telemetry values on hardware that exposes these registers.
