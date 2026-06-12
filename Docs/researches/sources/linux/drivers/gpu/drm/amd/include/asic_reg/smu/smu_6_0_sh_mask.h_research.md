# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_6_0_sh_mask.h

## Purpose

`smu_6_0_sh_mask.h` defines SMU 6.0 register bitfield masks and bit shifts. It complements `smu_6_0_d.h`: the address header names registers, while this file names the fields inside those registers. It is used by driver code that needs to compose, update, or decode values for clock, thermal, fan, GPIO, LCAC, power-management, SMC, and thermal-monitor registers.

The file is macro-only and guarded by `SMU_6_0_SH_MASK_H`. A local census shows 847 `#define` lines: 423 field mask macros, 423 matching field shift macros, and the include guard macro.

## Important APIs/Data Structures

The public API is a set of `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` macros. The naming convention is the main data structure:

- Every field has a mask macro ending in `_MASK`.
- The matching shift macro ends in `__SHIFT`.
- The register portion usually matches an address macro in `smu_6_0_d.h` without the `mm` or `ix` prefix, such as `CG_SPLL_FUNC_CNTL__SPLL_RESET_MASK` for `mmCG_SPLL_FUNC_CNTL`.
- Many full-width data fields use `0xffffffffL` masks and zero shifts, such as SMC indirect data, SMC message, SMC response, LCAC override, and SMC PC fields.

Major field groups include:

- Clock and PLL fields for `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, `CG_CLKPIN_CNTL*`, `MPLL_BYPASSCLK_SEL`, and clock selection registers.
- Thermal and fan fields for `CG_THERMAL_*`, `CG_MULT_THERMAL_*`, `CG_FDO_CTRL*`, and `CG_TACH_*`.
- General power and SCLK fields for `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, and profile index registers.
- GPIO field groups for pad enable, mask, pull-up/pull-down, receiver select, pin straps, interrupt status, interrupt acknowledge, polarity, type, and software-initiated interrupts.
- LCAC memory-controller fields for `LCAC_MC0..5`.
- Thermal-monitor replicated fields for `THM_TMON0` and `THM_TMON1` data registers, using `TEMP`, `VALID`, and `Z` bitfields.

There are no structs, enums, functions, or runtime variables.

## Control Flow

This header has no runtime control flow. Its compile-time flow is:

1. The preprocessor checks `SMU_6_0_SH_MASK_H`.
2. It defines mask/shift macros once.
3. Consumer code combines these macros with register values.

The typical runtime pattern lives in callers: read a register, clear a field with `~FIELD_MASK`, insert a shifted value with `value << FIELD__SHIFT`, and write the result back. For decoding, callers mask the register value and shift it down. Full-width fields use a zero shift and an all-ones mask, so they behave as pass-through 32-bit values.

## Dependencies

The file has no `#include` directives. Its practical dependencies are:

- The SMU 6.0 register address definitions in `smu_6_0_d.h`.
- AMDGPU register helper macros or local caller logic that performs mask-and-shift operations.
- Hardware documentation that defines the bit positions and field widths.
- Correct ASIC-generation selection so SMU 6.0 masks are not applied to SMU 7.0 or other generations.

The file depends on naming alignment with register address macros but does not enforce it mechanically.

## Integration Points

This header sits at the register-bitfield layer for SMU 6.0 AMDGPU code. It is likely included alongside the SMU 6.0 address header anywhere driver code programs or interprets SMU registers.

Important integration surfaces include:

- PLL programming: fields such as `SPLL_RESET`, `SPLL_SLEEP`, `SPLL_BYPASS_EN`, `SPLL_REF_DIV`, `SPLL_FB_DIV`, spread-spectrum fields, and SCLK mux update fields.
- Power-management configuration: `GLOBAL_PWRMGT_EN`, `STATIC_PM_EN`, `THERMAL_PROTECTION_*`, `VOLT_PWRMGT_EN`, dynamic spread-spectrum, and SCLK clock-gating fields.
- Thermal/fan management: thermal interrupt thresholds and masks, maximum/CTF temperature fields, FDO duty and PWM mode fields, and tachometer period fields.
- GPIO handling: broad 31-bit GPIO masks plus per-pin strap and interrupt-acknowledge macros.
- SMC mailbox and indirect access: full-width index, data, message, response, and PC fields.
- Thermal sensor decoding: repeated `TEMP`, `VALID`, and `Z` fields for left/right diode readings on TMON0 and TMON1.

## Risks

The highest risk is using these fields with a mismatched address header or ASIC generation. The macro names and integer constants will compile even if the target register layout differs, and the result can be incorrect clocking, thermal thresholds, power behavior, or SMC communication.

Other risks:

- Numeric constants are untyped; callers can pass masks where shifts are expected or combine unrelated fields without compiler diagnostics.
- Some masks omit an `L` suffix while most use one, so consumers should avoid assumptions about literal type width in unusual expression contexts.
- Repetitive TMON and GPIO per-bit definitions are vulnerable to generation drift; one wrong mask or shift can affect only a single sensor or GPIO bit and remain difficult to notice.
- Full-width `0xffffffffL` fields require care on platforms or tools that treat signed long constants differently, though kernel code usually handles these in unsigned register-value contexts.

## Test/Build Signals

There is no standalone executable behavior to test in this header. Useful signals are:

- Successful compilation of AMDGPU SMU 6.0 code that includes both address and mask headers.
- Absence of macro redefinition warnings when included through the intended ASIC register hierarchy.
- Static checks or generation diffs that verify each `_MASK` macro has a matching `__SHIFT` macro and that masks align with documented bit widths.
- Runtime hardware validation of PLL programming, thermal interrupt thresholds, fan/tachometer behavior, GPIO operations, SMC mailbox traffic, and thermal-monitor readings.

Build success only validates syntax and macro availability. Correctness depends on cross-checking against register documentation and exercising the hardware paths that consume the masks.
