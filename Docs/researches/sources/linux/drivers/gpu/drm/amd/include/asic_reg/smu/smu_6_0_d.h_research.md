# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_6_0_d.h

## Purpose

`smu_6_0_d.h` is a generated-style AMDGPU SMU 6.0 register address header. It exports numeric register identifiers for clock-generation, power-management, thermal-monitoring, GPIO pad, LCAC, and SMC mailbox/indirect-access blocks used by SMU-facing driver code. The file contains no functions or state; its value is the stable macro contract between ASIC-specific register programming code and the hardware register map.

The header uses a normal include guard, `SMU_6_0_D_H`, and consists almost entirely of `#define` constants. A local census shows 161 `#define` lines: 73 `mm*` memory-mapped register offsets, 87 `ix*` indirect/register-index addresses, and the include guard macro.

## Important APIs/Data Structures

The exported API is the macro namespace:

- `mm*` macros name direct register offsets, such as `mmCG_SPLL_FUNC_CNTL`, `mmCG_THERMAL_CTRL`, `mmGENERAL_PWRMGT`, `mmSCLK_PWRMGT_CNTL`, `mmGPIOPAD_*`, and `mmSMC_MESSAGE_*`.
- `ix*` macros name indirect or indexed register addresses, including `ixLCAC_MC*_CNTL`, `ixSMC_PC_C`, and the `ixTHM_TMON*_*_DATA` thermal-monitor families.
- SMC indirect-access aliases are provided both with numbered suffixes and generic names: `mmSMC_IND_INDEX_0`/`mmSMC_IND_INDEX`, and `mmSMC_IND_DATA_0`/`mmSMC_IND_DATA` share the same values.
- SMC mailbox registers are exposed as message/response pairs `mmSMC_MESSAGE_0..2` and `mmSMC_RESP_0..2`.

There are no C structs, enums, inline functions, or typed wrappers. Callers are expected to pass these constants to the surrounding AMDGPU register access macros and to pair them with bitfield definitions from a corresponding shift/mask header.

## Control Flow

This file has compile-time control flow only:

1. The preprocessor checks `SMU_6_0_D_H`.
2. If not already included, it defines the guard and the register constants.
3. Consumer translation units use the expanded integer constants in register read/write expressions.

At runtime, control flow is owned by the caller. Typical caller behavior is to choose a register macro based on ASIC path, then issue MMIO or indirect SMC access through AMDGPU helper macros. The aliases for SMC indirect ports allow code to address the first SMC indirect port either generically or through the `_0` form.

## Dependencies

The file has no `#include` directives and no direct source-level dependency on other headers. Its practical dependencies are naming and value compatibility with:

- SMU 6.0 hardware register documentation.
- AMDGPU register access helpers that interpret `mm*` and `ix*` constants correctly.
- `smu_6_0_sh_mask.h`, which provides bit masks and shifts for many of the register names defined here.
- ASIC-family include selection code that ensures SMU 6.0 register definitions are not mixed with incompatible SMU generations.

## Integration Points

The header integrates at the ASIC register-definition layer under `drivers/gpu/drm/amd/include/asic_reg/smu`. It is intended to be included by AMDGPU SMU/power-management code for register programming on SMU 6.0-era hardware.

Important integration surfaces include:

- Clock and PLL control: `mmCG_SPLL_FUNC_CNTL*`, `mmSPLL_CNTL_MODE`, spread-spectrum and autoscale registers.
- Thermal and fan/tachometer handling: `mmCG_THERMAL_*`, `mmCG_MULT_THERMAL_*`, `mmCG_FDO_CTRL*`, `mmCG_TACH_*`, and `ixTHM_TMON*` sensor data registers.
- Power management: `mmGENERAL_PWRMGT`, `mmSCLK_PWRMGT_CNTL`, `mmTARGET_AND_CURRENT_PROFILE_INDEX`, `mmCG_ULV_*`, and `mmCG_DISPLAY_GAP_CNTL`.
- GPIO pad control and interrupt state: the `mmGPIOPAD_*` block.
- SMC communication: `mmSMC_IND_*`, `mmSMC_MESSAGE_*`, `mmSMC_RESP_*`, and `ixSMC_PC_C`.

## Risks

The main risk is silent hardware misprogramming if a constant is wrong or used with the wrong ASIC generation. These are raw numeric definitions, so the compiler cannot distinguish direct MMIO offsets from indirect addresses or validate that a bitfield mask from another generation matches a register from this file.

Other risks:

- The generic SMC aliases may hide which indirect port is being used if mixed with numbered forms carelessly.
- Several register families have repetitive numbered entries; copy/paste or generation errors would be hard to detect by type checking.
- Consumer code must know whether an `mm*` or `ix*` macro belongs to the correct access path.
- Pairing this address header with a mismatched shift/mask header can compile cleanly while producing incorrect register values.

## Test/Build Signals

There is no standalone unit test target for this header. Useful validation signals are:

- C compilation of AMDGPU code paths that include the SMU 6.0 register headers.
- Preprocessor checks that expected macro names expand without collision or redefinition warnings.
- Hardware or emulator testing of SMU mailbox, power-management, thermal, fan, GPIO, and clock paths on SMU 6.0 devices.
- Static review against the generated register source or vendor register documentation.

Because the file is macro-only, build success mainly proves syntactic availability. Behavioral confidence depends on register-level integration tests and real hardware exercise.
