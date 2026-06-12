# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_9_0_offset.h

## Purpose

`thm_9_0_offset.h` is a generated AMD GPU register-offset header for THM block revision 9.0. It maps `mm...` symbolic register names to offsets inside the `thm_thm_SmuThmDec` address block, documented with base address `0x59800`.

The file is the address map used by THM 9.0 consumers. It covers thermal controller registers, GPIO and interrupt controls, TMON data windows, die temperature, fan and pump controls, BACO-related registers, sideband management, SMBus management, and TMON remote register ranges.

## Important APIs/Data Structures

The interface is a set of preprocessor macros guarded by `_thm_9_0_OFFSET_HEADER`.

- Each `mm<REGISTER>` macro defines a register offset, for example `mmTHM_TCON_CUR_TMP` at `0x0000`, `mmTHM_TCON_HTC` at `0x0001`, and `mmTHM_TCON_THERM_TRIP` at `0x0002`.
- Every offset has a paired `mm<REGISTER>_BASE_IDX` macro. All base indices in this file are `0`.
- GPIO, interrupt, and thermal monitor register families occupy early offsets from `0x0004` through the TMON1 block.
- Temperature, fan, pump, and local thermal controller registers occupy the middle region, including `mmTHM_DIE1_TEMP`, `mmCG_MULT_THERMAL_CTRL`, `mmCG_FDO_CTRL*`, `mmCG_PUMP_CTRL*`, and `mmTHM_TCON_LOCAL*`.
- BACO, crystal, SBTSI, SBRMI, and SMBus registers follow, including `mmTHM_BACO_CNTL`, `mmXTAL_CNTL`, `mmSBTSI_REMOTE_TEMP`, `mmSBRMI_COMMAND`, and `mmSMBUS_TIMING_CNTL*`.
- TMON remote ranges are represented by start/end offsets for TMON0 through TMON3, ending at `mmTHM_TMON3_REMOTE_END` at `0x01ff`.

The header does not define structs or functions. The macro list itself is the generated data model.

## Control Flow

There is no executable control flow. The practical access flow is:

1. Consumer selects the THM 9.0 offset macro for a target register.
2. Consumer passes that offset to AMDGPU MMIO/register access helpers, normally with base index `0`.
3. Consumer optionally uses matching shift/mask macros to interpret or update the returned 32-bit value.

The generated order mirrors hardware register ordering, so range-based users can infer contiguous windows such as TMON0/1 RDIL and RDIR data blocks or TMON remote start/end spans.

## Dependencies

This header has no `#include` dependencies. It depends on generated THM 9.0 hardware metadata and on consumers following AMDGPU register-access conventions.

Expected companion files include:

- `thm_9_0_default.h` for reset/default values for many registers defined here.
- A THM 9.0 shift/mask header for field-level semantics.
- ASIC-specific AMDGPU code that selects THM 9.0 register definitions.

## Integration Points

The header integrates with AMDGPU thermal-management, fan-control, pump-control, low-power/BACO, sideband, and SMBus management code for THM 9.0 ASICs.

Important integration areas include:

- Thermal controller setup through `mmTHM_TCON_*` registers.
- GPIO pad control for PROCHOT, THERMTRIP, PWM, tachometer, pump, and MACO signals.
- Interrupt enable/control/status handling for thermal events.
- TMON data access through RDIL/RDIR data windows and remote range definitions.
- Fan/pump policy programming through `mmCG_FDO_*`, `mmCG_TACH_*`, and `mmCG_PUMP_*`.
- BACO transition and SMBus address-range programming through `mmTHM_BACO_*` and `mmSMBUS_BACO_*`.

## Risks

- A wrong offset can redirect a register access to unrelated hardware, which is especially risky for thermal trip, fan/pump, BACO, sideband, or SMBus registers.
- The file does not encode access permissions, volatility, side effects, or required sequencing.
- The `mm` naming convention is specific to this generation's generated headers. Mixing THM 9.0 offsets with THM 15.0.0 `reg` macros or masks can produce compile errors or worse, incorrect accesses if names are manually bridged.
- All base indices are `0`; consumers may accidentally assume this holds for other register blocks.
- Remote start/end range macros identify large windows but do not validate iteration bounds or stride assumptions in consumer code.

## Test/Build Signals

Build coverage comes from C code compiling with these macros. This catches missing names and include-guard issues, but not semantic offset errors.

Useful validation signals include:

- Generated-register consistency checks ensuring each `mm...` offset matches the authoritative THM 9.0 register database.
- Static comparison with `thm_9_0_default.h` to catch defaults without offsets or offsets without expected defaults where appropriate.
- Hardware register smoke tests for thermal readings, interrupt behavior, fan/pump controls, BACO timing, sideband commands, SMBus timing, and remote TMON range access.
- Runtime debug dumps that confirm expected register values appear at the offsets defined in this file.
