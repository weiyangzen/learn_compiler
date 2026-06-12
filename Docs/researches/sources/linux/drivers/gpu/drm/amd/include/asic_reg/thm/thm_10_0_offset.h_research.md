# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_10_0_offset.h

## Purpose

This header defines THM 10.0 register offsets and base-index constants for AMDGPU. It maps symbolic thermal, SMBus/SBI, SBRMI, and remote-monitor register names to offsets in the `thm_thm_SmuThmDec` address block, whose documented base address is `0x59800`.

It is the address companion to THM 10.0 default and shift/mask headers. Consumers use these `mm...` macros to select registers for thermal management and sideband-management operations.

## Important APIs/Data Structures

- Header guard: `_thm_10_0_OFFSET_HEADER`.
- Register offset macros use the generated `mm<REGISTER>` style.
- Every register has a paired `mm<REGISTER>_BASE_IDX`, and all base-index values in this file are `0`.
- Thermal controller front-end registers occupy low offsets:
  - `mmTHM_TCON_CUR_TMP` at `0x0000`.
  - `mmTHM_TCON_HTC` at `0x0001`.
  - `mmTHM_TCON_THERM_TRIP` at `0x0002`.
  - `mmTHM_CTF_DELAY` and `mmTHM_GPIO_PROCHOT_CTRL` at `0x0003` and `0x0004`.
- Thermal interrupt registers are at `0x000a` through `0x000c`.
- TMON0 sensor data windows include `RDIL0` through `RDIL15` at `0x000d` through `0x001c`, and `RDIR0` through `RDIR15` at `0x001d` through `0x002c`.
- TMON0 control/status registers include `INT_DATA`, `CTRL`, `CTRL2`, and `DEBUG` at `0x002d` through `0x0030`.
- Die/software temperature and thermal range/configuration registers sit around `0x0055` through `0x005e`.
- Local TCON registers `mmTHM_TCON_LOCAL0` through `mmTHM_TCON_LOCAL13` occupy `0x006e` through `0x007b`.
- SBI, SBRMI, and SMBus control/data/timing/status registers occupy `0x0080` through `0x00a7`.
- Remote TMON ranges are represented by start/end registers:
  - TMON0: `0x0100` to `0x013f`.
  - TMON1: `0x0140` to `0x017f`.
  - TMON2: `0x0180` to `0x01bf`.
  - TMON3: `0x01c0` to `0x01ff`.

There are no functions, structs, or enums. The register map is represented entirely by macros.

## Control Flow

The file has no runtime control flow. Runtime users select an offset macro, combine it with the base index required by the AMDGPU register access mechanism, and perform reads or writes. Field-level packing and extraction must come from the matching shift/mask header.

Thermal-management control flow is external to this file. Typical flows include reading current temperature, configuring HTC/trip/PROCHOT thresholds, enabling thermal interrupts, sampling TMON data windows, and accessing SBI/SMBus/SBRMI registers in ordered command/data/status sequences.

## Dependencies

This header has no direct includes. It depends on the THM 10.0 hardware address map and on matching names in `thm_10_0_default.h` for reset values. Field-level consumers require a matching THM 10.0 shift/mask header.

The offsets are meaningful only with the documented THM base address and register-access helpers that understand the `_BASE_IDX` convention.

## Integration Points

The low THM offsets integrate with thermal reporting, hardware thermal control, PROCHOT, and interrupt handling. TMON0 data and control offsets integrate with thermal sensor sampling and calibration. The local TCON range provides per-local-sensor or per-local-threshold control points.

The SBI/SMBus/SBRMI offsets integrate thermal logic with sideband management interfaces and remote management/status reporting. The remote TMON start/end offsets reserve contiguous address ranges for four remote monitor windows.

## Risks

- The map is generation-specific. THM offsets from another generation may have similar names but different locations or semantics.
- Large contiguous ranges, especially TMON data and remote monitor windows, are vulnerable to off-by-one errors in loops.
- All `_BASE_IDX` values are `0`; consumers must not infer that the same base index applies to unrelated address spaces.
- Offsets alone do not describe register side effects, access permissions, required delays, or clear-on-read/write-one-to-clear behavior.
- Live temperature and sideband status registers can change asynchronously, so register-dump comparisons need timing context.

## Test/Build Signals

Successful compilation verifies macro availability for THM 10.0 consumers. Runtime validation requires hardware access: current temperature reads should change plausibly, threshold and interrupt programming should produce expected events, TMON data windows should return coherent samples, SBI/SMBus/SBRMI command paths should complete, and remote monitor offsets should align with register dumps for supported devices.
