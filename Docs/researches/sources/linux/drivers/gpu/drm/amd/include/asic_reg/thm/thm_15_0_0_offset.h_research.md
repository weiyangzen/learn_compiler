# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_15_0_0_offset.h

## Purpose

`thm_15_0_0_offset.h` is a generated AMD GPU register-offset header for the THM block revision 15.0.0. It maps symbolic THM, SMUSBI, SBRMI, SBTSI, and SMBUS register names to numeric offsets within the `thm_thm_SmuThmDec` address block whose documented base address is `0x59800`.

The header is a compile-time contract, not executable code. It lets AMDGPU driver code refer to hardware registers by stable macro names such as `regTHM_TCON_CUR_TMP`, `regTHM_TCON_HTC`, `regSBTSI_REMOTE_TEMP`, or `regSMBUS_CNTL0` instead of embedding raw offsets.

## Important APIs/Data Structures

The exported interface is entirely C preprocessor macros guarded by `_thm_15_0_0_OFFSET_HEADER`.

- `regTHM_*` macros define THM controller, thermal limit, temperature, and power-management register offsets. Examples include `regTHM_TCON_CUR_TMP` at `0x0000`, `regTHM_TCON_THERM_TRIP` at `0x0002`, `regTHM_SW_TEMP` at `0x0006`, and `regTHM_PWRMGT` at `0x001b`.
- `regCG_*` macros cover thermal control/status registers shared with clock-generation or thermal-management logic, such as `regCG_MULT_THERMAL_CTRL`, `regCG_MULT_THERMAL_STATUS`, and `regCG_THERMAL_RANGE`.
- `regTHM_TCON_LOCAL2` through `regTHM_TCON_LOCAL15` expose local sensor and temperature aggregation registers.
- `regTHM_DIE1_TEMP`, `regTHM_DIE2_TEMP`, and `regTHM_DIE3_TEMP` expose per-die temperature register offsets.
- `regSMUSBI_*`, `regSBTSI_REMOTE_TEMP`, `regSBRMI_*`, and `regSMBUS_*` macros describe remote management, sideband, and SMBus-related offsets.
- Every offset macro has a paired `<macro>_BASE_IDX` macro, and all base index values in this file are `0`.

The file does not define C structs or functions. The macro naming convention is the data structure: `reg` prefix, register basename, optional family prefix, and `_BASE_IDX` companion.

## Control Flow

There is no runtime control flow. Compile-time inclusion follows a simple path:

1. Include guard prevents duplicate macro definitions.
2. The file defines all THM 15.0.0 register offsets for the address block.
3. Consumer code combines these offsets with the selected MMIO access path and, when needed, bitfield definitions from the matching `thm_15_0_0_sh_mask.h`.

The implicit access flow in driver code is usually: choose an ASIC-specific register macro, compute or pass the MMIO register address through AMDGPU register helpers, then read or write a 32-bit register value.

## Dependencies

This header has no `#include` dependencies. It depends on consumers agreeing on AMDGPU register macro conventions and on the hardware register map for THM 15.0.0.

Practical companion files are expected to include:

- `thm_15_0_0_sh_mask.h` for bit shifts and masks for the registers named here.
- Other ASIC register headers or generated AMDGPU include layers that select the correct generation-specific register set.

The header relies on the C preprocessor and can be included by C or C-compatible generated code.

## Integration Points

The main integration point is AMDGPU's hardware access code for thermal, power, sideband, and management features on ASICs that use THM 15.0.0. These macros are likely consumed by code that configures thermal limits, reads die temperatures, handles PROCHOT/thermal trip state, or coordinates sideband/SMBus management.

The 15.0.0 map differs from older THM maps by using the `reg` prefix and by placing the visible register set densely at low offsets plus sideband/SMBus registers around `0x0124` through `0x014d`. Consumers must include the header matching the ASIC generation; reusing a `thm_9_0` offset with this generation would address the wrong register.

## Risks

- Offset drift is the primary risk. A wrong numeric value can make the driver read or write a different hardware register.
- Prefix mismatch is a compatibility risk. THM 15.0.0 uses `reg...` macro names here, while older THM 9.0 offset headers in this tree use `mm...` names.
- Base-index assumptions are simple because every `_BASE_IDX` is `0`; if future generated headers introduce additional base indices, code that hard-codes index `0` may not generalize.
- The header carries no type checking, range checking, or access permissions. Read-only, write-only, sticky, and side-effect registers are indistinguishable at this layer.
- Registers for thermal trip, PROCHOT, SMBus trigger, and sideband command/status can have hardware side effects when accessed by consumers, but this file cannot express those semantics.

## Test/Build Signals

Build coverage comes from C compilation of AMDGPU code that includes this header. Undefined macro failures catch missing names, but not wrong offsets.

Useful validation signals include:

- Preprocessor or compile tests for consumers that reference `regTHM_*`, `regCG_*`, `regSMUSBI_*`, `regSBRMI_*`, and `regSMBUS_*` macros.
- ASIC bring-up tests that confirm thermal readings, PROCHOT handling, SMBus access, and sideband management still work on THM 15.0.0 hardware.
- Register-map consistency checks against generated source data, especially around the sparse transition from thermal registers to sideband/SMBus offsets.
- Driver runtime logs or debugfs register dumps showing expected THM register values at the offsets defined here.
