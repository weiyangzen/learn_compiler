# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_15_0_0_sh_mask.h

## Purpose

`thm_15_0_0_sh_mask.h` is the bitfield companion for the THM 15.0.0 offset header. It defines the shift positions and bit masks needed to extract or compose fields inside THM, SMUSBI, SBRMI, SBTSI, SMBus, and GPIO-style THM registers.

This file does not locate registers; it describes the shape of the 32-bit register values after a consumer has selected an address from `thm_15_0_0_offset.h`.

## Important APIs/Data Structures

The exported API is a collection of preprocessor macros guarded by `_thm_15_0_0_SH_MASK_HEADER`.

- For each register field, a `<REGISTER>__<FIELD>__SHIFT` macro gives the low-bit position.
- The corresponding `<REGISTER>__<FIELD>_MASK` macro gives the full field mask in the 32-bit register value.
- Thermal controller fields include current temperature selection and slew settings in `THM_TCON_CUR_TMP`, HTC/PROCHOT controls in `THM_TCON_HTC`, and thermal-trip controls in `THM_TCON_THERM_TRIP`.
- Temperature and aggregation fields include `THM_SW_TEMP__SW_TEMP`, `CG_MULT_THERMAL_STATUS__ASIC_MAX_TEMP`, `CG_THERMAL_RANGE__ASIC_T_MAX`, local TMAX/TMIN and sensor ID fields, and per-die `THM_DIE*_TEMP__TEMP` plus `VALID`.
- Sideband fields include `SMUSBI_SBIREGADDR`, `SMUSBI_SBICTRL`, `SMUSBI_TIMING`, and `SMUSBI_HS_TIMING`.
- Remote management fields include `SBTSI_REMOTE_TEMP`, `SBRMI_CONTROL`, `SBRMI_COMMAND`, SBRMI write/read data byte lanes, core-enable, APIC, and MCE status fields.
- SMBus fields include control, block command, timing, trigger, UDID, SMBus pad, and alert-pin controls.

The macros encode field widths through the mask. For example, a consumer can update a field with a pattern equivalent to clearing `<FIELD>_MASK`, shifting the new value by `<FIELD>__SHIFT`, masking it, and writing the result back.

## Control Flow

There is no executable control flow. The compile-time usage pattern is:

1. Consumer includes the matching THM 15.0.0 offset header and this shift/mask header.
2. Consumer reads a register using an offset macro.
3. Consumer extracts a field with `value & MASK` and `>> SHIFT`, or constructs a field with `(field << SHIFT) & MASK`.
4. Consumer writes back the updated register value if the hardware register is writable.

The file's organization follows register order. Each comment names the register, followed by all shift macros for that register and then all mask macros for the same fields.

## Dependencies

This header has no direct includes. Its correctness depends on the same generated register database as `thm_15_0_0_offset.h`.

It is intended to be used with:

- `thm_15_0_0_offset.h`, which supplies the register offsets.
- AMDGPU register helper macros or functions that perform masked field updates.
- C code that treats these masks as 32-bit register values; the constants use an `L` suffix.

No external library dependency is present.

## Integration Points

The header integrates with thermal-management paths that interpret or configure THM registers for ASIC generation 15.0.0. Key integration areas include current temperature selection and range handling, HTC/PROCHOT event management, thermal-trip threshold handling, TMON/local sensor aggregation, die-temperature validity, sideband interface timing, SBRMI command payload/status handling, SMBus command/timing/UDID setup, and alert/prochot GPIO pad control.

It is also a compatibility boundary between generated ASIC register metadata and handwritten driver logic. Any driver field name used in a read-modify-write sequence must match these macro names exactly.

## Risks

- A wrong shift or mask can silently corrupt adjacent fields during masked writes or return misleading thermal/status values during reads.
- Multi-bit fields require consumers to validate value ranges before shifting. The macros do not prevent out-of-range values from being truncated by masks.
- Some fields are status or sticky status bits, while others are control bits; this header does not indicate access type or write-one-to-clear behavior.
- The file covers safety-sensitive thermal and trip controls. Misusing `THERM_TP`, `CTF_THRESHOLD_EXCEEDED`, HTC limits, PROCHOT routing, or SMBus trigger fields could affect throttling, shutdown signaling, or management-bus behavior.
- The naming convention is generation-specific. Mixing these masks with offsets from another THM generation can decode unrelated bits.

## Test/Build Signals

Build signals are mainly compile-time macro resolution and C syntax validity when consumers include the header.

Higher-value validation requires hardware or generated-register checks:

- Unit-style macro checks can confirm common mask/shift pairs are internally consistent, for example `(MASK >> SHIFT)` has the expected field width.
- Register-map generation tests should compare these definitions with the authoritative ASIC database.
- Runtime THM tests should confirm temperature extraction, die-valid bits, HTC configuration, PROCHOT event routing, sideband commands, and SMBus timing/trigger behavior on THM 15.0.0 hardware.
- Static review should pay particular attention to high-bit masks such as `0x80000000L`, full-width masks such as `0xFFFFFFFFL`, and fields with nonzero shifts that cross byte or word boundaries.
