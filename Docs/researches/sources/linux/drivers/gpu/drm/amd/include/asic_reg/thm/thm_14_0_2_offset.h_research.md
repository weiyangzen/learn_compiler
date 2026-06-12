# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_14_0_2_offset.h

## Purpose

This header defines THM 14.0.2 register offsets for the AMD GPU thermal-management address block `thm_thm_SmuThmDec`. The block comment identifies a base address of `0x59800`; each `reg*` macro provides a register offset within that block, and each matching `*_BASE_IDX` macro identifies base index `0`.

The file is an address map, not a bitfield map. It tells consumers where registers live, while the matching `thm_14_0_2_sh_mask.h` file tells consumers how to interpret or build the 32-bit values stored at those addresses.

## Important APIs/Data Structures

The API is a set of preprocessor constants:

- `regTHM_TCON_CUR_TMP` through `regTHM_SW_TEMP` describe core thermal controller, CTF delay, GPIO, interrupt, and software temperature registers at low offsets `0x0000` through `0x000d`.
- `regCG_MULT_THERMAL_CTRL`, `regCG_MULT_THERMAL_STATUS`, `regCG_THERMAL_RANGE`, `regCG_FDO_CTRL*`, `regCG_TACH_*`, `regCG_PUMP_*`, and `regCG_THERMAL_STATUS` describe fan, tachometer, pump, range, and multi-thermal registers.
- `regTHM_TCON_LOCAL2` through `regTHM_TCON_LOCAL15` describe local Tj/sensor reporting registers in the `0x001d` through `0x002a` range.
- `regTHM_BACO_CNTL`, `regTHM_BACO_TIMING0`, `regTHM_BACO_TIMING1`, `regTHM_BACO_TIMING2`, and `regTHM_BACO_TIMING` describe BACO-related control and timing registers.
- `regXTAL_CNTL` and `regTHM_PWRMGT` describe clock/crystal and thermal power-management control registers.
- `regSMUSBI_*`, `regSBTSI_REMOTE_TEMP`, `regSBRMI_*`, `regSMBUS_*`, and `regSMBUS_BACO_*` describe the sideband/remote-management and SMBus portion of the THM block, from roughly `0x0158` through `0x018c`.

Every register offset macro is paired with a `*_BASE_IDX` macro set to `0`, giving consumers both the offset and the base-index selector expected by the generated register-access convention.

## Control Flow

There is no runtime control flow. The header contributes address constants at preprocessing time. The practical usage flow is:

1. ASIC-specific driver code includes the 14.0.2 offset header.
2. A register access helper receives or expands a `reg*` offset and `*_BASE_IDX`.
3. The helper combines the selected base address with the offset to form the final hardware address.
4. The consumer uses the matching shift/mask header to manipulate fields in the register value.

The header itself neither reads nor writes hardware; all ordering, locking, polling, and error handling are implemented by consumers.

## Dependencies

The file has no include dependencies and relies only on C preprocessor constants. It depends semantically on the THM 14.0.2 address block base `0x59800` and on consumers that understand the `regNAME` plus `regNAME_BASE_IDX` naming convention.

The offset list should be kept in sync with `thm_14_0_2_sh_mask.h`. Offsets without matching field definitions may still be valid full-width registers, but a mismatch between names in the offset file and names in the mask file is a strong signal of generated-header drift.

## Integration Points

This file is the register-address half of the THM 14.0.2 interface. It integrates with thermal control code that reads current temperature, manages HTC/PROCHOT and therm-trip behavior, configures GPIO pins, controls fan and pump outputs, and handles THM interrupts.

It also integrates with low-power and sideband management paths. The BACO offsets expose registers for power-state entry/exit control and timing. The SMUSBI, SBTSI, SBRMI, and SMBus offsets expose registers used for remote temperature and management transactions.

The base-index macros are a key integration detail because generated AMD register-access layers commonly need both a block selector and an offset. A missing or changed base index would affect every access to the associated register even if the offset value stayed the same.

## Risks

The primary risk is using this 14.0.2 address map with the wrong ASIC generation or a mismatched shift/mask file. Register names may overlap across generations while offsets or field meanings differ.

The low-offset thermal-control registers and high-offset SMBus/BACO registers live in the same address block but serve different hardware functions. A wrong offset macro can therefore cause real thermal, fan, pump, sideband, or low-power-state side effects.

The gaps in the offset sequence are meaningful. Consumers should not infer that omitted offsets are safe, unused, or compatible with adjacent registers.

Because all values are macros, there is no type checking to stop a consumer from pairing `regSMBUS_*` offsets with unrelated THM masks or from applying 13.0.2 field masks to 14.0.2 addresses.

## Test/Build Signals

There are no direct tests in this header. Useful validation comes from compiling AMDGPU code paths that include the 14.0.2 THM headers and from generated-header consistency checks.

Simple signals include the include guard `_thm_14_0_2_OFFSET_HEADER`, the presence of a `*_BASE_IDX` for every `reg*` offset, base index values consistently set to `0`, and alignment between register names in this offset file and field groups in `thm_14_0_2_sh_mask.h`.

