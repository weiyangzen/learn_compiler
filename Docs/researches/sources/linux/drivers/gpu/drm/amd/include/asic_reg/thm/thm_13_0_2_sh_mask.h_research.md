# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_13_0_2_sh_mask.h

## Purpose

This header is the THM 13.0.2 shift/mask contract for the AMD GPU thermal-management register block named `thm_thm_SmuThmDec`. It contains preprocessor constants for bitfield positions (`__SHIFT`) and bitfield masks (`_MASK`) rather than executable code. Driver code that targets this ASIC register layout can include this file to compose register writes, decode register reads, and avoid embedding raw bit positions in implementation code.

The file is broad for a shift/mask header: it covers normal thermal controller registers, PROCHOT and therm-trip GPIO controls, fan and pump controls, thermal monitor data, local Tj maximum reporting, power-management fields, MACO GPIO enable control, SBTSI/SBRMI remote-management registers, SMBus timing/control registers, and remote monitor range registers.

## Important APIs/Data Structures

The public API is the macro namespace. Each field is expressed as a pair such as `THM_TCON_HTC__HTC_EN__SHIFT` and `THM_TCON_HTC__HTC_EN_MASK`; consumers combine the shift and mask to insert or extract values from 32-bit register words.

Important macro groups include:

- `THM_TCON_CUR_TMP`, `THM_TCON_HTC`, `THM_TCON_THERM_TRIP`, and `THM_CTF_DELAY` for current temperature selection, HTC/PROCHOT status and interrupts, therm-trip behavior, and CTF delay.
- `THM_GPIO_PROCHOT_CTRL`, `THM_GPIO_THERMTRIP_CTRL`, `THM_GPIO_PWM_CTRL`, `THM_GPIO_TACHIN_CTRL`, `THM_GPIO_PUMPOUT_CTRL`, `THM_GPIO_PUMPIN_CTRL`, and `THM_GPIO_MACO_EN_CTRL` for shared GPIO pad fields such as pull-up/down, Schmitt enable, receive selection, output-enable override, data override, and pin state.
- `THM_THERMAL_INT_ENA`, `THM_THERMAL_INT_CTRL`, and `THM_THERMAL_INT_STATUS` for thermal interrupt enables, thresholds, and detect bits.
- `THM_TMON0_*` and `THM_TMON1_*` data/control fields for many local and remote thermal monitor readings. The repeated `RDIL*` and `RDIR*` fields expose `Z`, `VALID`, and `TEMP` fields.
- `THM_DIE1_TEMP`, `THM_DIE2_TEMP`, `THM_DIE3_TEMP`, `THM_SW_TEMP`, `CG_MULT_THERMAL_*`, `CG_THERMAL_RANGE`, `CG_FDO_*`, `CG_TACH_*`, `CG_PUMP_*`, and `CG_THERMAL_STATUS` for software temperature, multi-thermal status, fan duty/output, tachometer, pump, and thermal status fields.
- `THM_TCON_LOCAL0` through `THM_TCON_LOCAL15` for local Tj maximum and associated sensor/remote-sensor IDs.
- `XTAL_CNTL` and `THM_PWRMGT` for reference clock, crystal, clock gating, fan/pump gate, and prototype TSEN clock-toggle fields.
- `SBTSI_REMOTE_TEMP`, `SBRMI_*`, and `SMBUS_*` for remote temperature, RMI command/data/status registers, SMBus timing, UDID, and trigger control.
- `THM_TMON0_REMOTE_*`, `THM_TMON1_REMOTE_*`, and `THM_TMON2_REMOTE_*` for full-width remote monitor range values.

The include guard `_thm_13_0_2_SH_MASK_HEADER` is part of the header contract and prevents duplicate macro definition in normal C translation units.

## Control Flow

There is no runtime control flow. The file is evaluated by the C preprocessor and contributes constants to whichever translation unit includes it. The practical flow is compile-time:

1. A consumer includes the 13.0.2 THM register headers for an ASIC-specific code path.
2. The preprocessor exposes field shifts and masks.
3. C code reads or builds a 32-bit register value using these constants.
4. The compiler emits ordinary arithmetic and bitwise operations with immediate constants.

Because the macros are data definitions, all sequencing and hardware access ordering live in the consumer code, not in this header.

## Dependencies

This header has no C includes and depends only on the preprocessor. It assumes that consumers already know the corresponding register addresses, normally supplied by a matching 13.0.2 offset header or another generated address source. The field names align with THM register names, so the dependency is semantic: the offsets and the shift/mask definitions must describe the same hardware generation.

It also depends on AMD's generated register naming convention. The stable delimiter pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` is what lets common bitfield helpers work across many generated register headers.

## Integration Points

The main integration point is ASIC-specific thermal and power-management code that accesses THM registers. That code can use an offset macro for a register address and this file's field macros for the bit layout. For example, `THM_TCON_HTC__HTC_TMP_LMT_MASK` and `THM_TCON_HTC__HTC_TMP_LMT__SHIFT` describe how to place or extract the HTC temperature limit once the consumer has read the `THM_TCON_HTC` register.

The large TMON section is an integration point for code that reads many sensor lanes and validates data before converting thermal readings. The `VALID` and `TEMP` fields are especially important because consumers should not treat a raw temperature field as trustworthy unless the corresponding valid bit is set.

The SBRMI and SMBus sections integrate thermal management with sideband management interfaces. Fields such as `SBRMI_COMMAND__CommandSent`, `SBRMI_COMMAND__Status`, `SMBUS_CNTL0__THM_READY`, and SMBus timing margins provide the bit layout for firmware/management plumbing that sits beside ordinary fan and temperature control.

## Risks

The main risk is generation mismatch. A consumer using 13.0.2 masks with another generation's offsets or hardware can write the wrong bits even when the code compiles cleanly.

The file exposes reserved and generation-specific fields, such as reserved therm-trip bits and prototype/MACO-related fields. Writing these without the matching hardware programming model can disturb thermal protection, GPIO behavior, or low-power state transitions.

Because the macros are untyped numeric constants, the compiler cannot prevent using a mask with the wrong register. Review and generated-header consistency checks are the main defenses.

The repeated thermal-monitor macros increase copy/paste risk in consumers. `RDIL`, `RDIR`, `TMON0`, `TMON1`, and remote-range names are similar but not interchangeable.

## Test/Build Signals

There are no standalone unit tests in this header and no executable logic to run directly. Useful build signals are preprocessor and compiler success in ASIC-specific AMDGPU code paths that include this file.

Static checks that can catch obvious damage include confirming the include guard is unique, every exposed field has matching `__SHIFT` and `_MASK` definitions, masks stay within 32 bits, and generated macro names remain consistent with the corresponding register offset header for the same ASIC generation.

