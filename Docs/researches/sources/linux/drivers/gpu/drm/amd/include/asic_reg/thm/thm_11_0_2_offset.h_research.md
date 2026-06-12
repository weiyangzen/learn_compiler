# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_11_0_2_offset.h

## Purpose
This generated AMDGPU register header maps a small THM 11.0.2 thermal-management register subset to register offsets and base-index constants. It supplies address constants for temperature status, fan control, tachometer control/status, thermal interrupts, thermal trips, BACO control, and current thermal status.

## Important APIs/Data Structures
- Header guard: `_thm_11_0_2_OFFSET_HEADER`.
- Register offset macro pattern: `mm<REGISTER>` gives the register offset, and `mm<REGISTER>_BASE_IDX` gives the register base index used by AMDGPU register-access helpers.
- Thermal status and fan/tachometer offsets: `mmCG_MULT_THERMAL_STATUS`, `mmCG_FDO_CTRL0`, `mmCG_FDO_CTRL1`, `mmCG_FDO_CTRL2`, `mmCG_TACH_CTRL`, `mmCG_TACH_STATUS`, and `mmCG_THERMAL_STATUS`.
- Thermal interrupt/trip offsets: `mmTHM_THERMAL_INT_ENA`, `mmTHM_THERMAL_INT_CTRL`, and `mmTHM_TCON_THERM_TRIP`.
- Power-state control offset: `mmTHM_BACO_CNTL`.
- Every `_BASE_IDX` constant in this file is `0`, so the offset constants select registers in base index zero.

## Control Flow
There is no executable control flow. Consumer code passes these `mm*` constants to register read/write macros or helper functions. The expected sequence is: choose the THM 11.0.2 register constant, read or write the raw 32-bit register, and use the companion `thm_11_0_2_sh_mask.h` field definitions to decode or compose specific bitfields.

## Dependencies
- Depends only on the C preprocessor.
- Intended to be included together with the THM 11.0.2 shift/mask header for field-level access.
- Depends semantically on AMDGPU's generated-register naming convention where `mm` constants identify memory-mapped register offsets and `_BASE_IDX` selects an address base.
- Correctness depends on the ASIC register map for THM 11.0.2.

## Integration Points
- Thermal-management code uses the interrupt and trip offsets to enable/disable thermal interrupts, set threshold behavior, and configure thermal-trip behavior.
- Fan-control code uses the `CG_FDO_CTRL*`, `CG_TACH_CTRL`, and `CG_TACH_STATUS` offsets for PWM and tachometer operations.
- Sensor/status code uses `CG_MULT_THERMAL_STATUS` and `CG_THERMAL_STATUS` to read aggregate thermal information and fan duty status.
- BACO or low-power transition code can use `THM_BACO_CNTL` to reach the THM-related BACO control register.
- These offsets are the address half of a register contract; the bit-layout half lives in the matching shift/mask header.

## Risks
- Using an offset from this 11.0.2 map on a different ASIC revision can read or write the wrong hardware register while still compiling cleanly.
- The file does not describe units, write ordering, reset values, volatile behavior, or read-clear/write-one-to-clear semantics; consumers must get those from hardware documentation or established driver code.
- The `mm` naming differs from `reg` naming used by some other generated headers, so mechanical generation or migration code must preserve the expected access macro style.
- The small register subset can tempt consumers to assume unsupported THM registers do not exist; it only states what this generated header exposes.

## Test/Build Signals
- Build signals are missing macro errors in AMDGPU code that includes this register family or duplicate/conflicting macro definitions if the wrong generated headers are combined.
- Runtime signals include plausible thermal readings, controllable fan/tachometer behavior, correct thermal interrupt delivery, and no register-access faults on 11.0.2 hardware.
- Hardware smoke tests should cover both read-only status offsets and writable control offsets because address errors can be invisible until a write path executes.
