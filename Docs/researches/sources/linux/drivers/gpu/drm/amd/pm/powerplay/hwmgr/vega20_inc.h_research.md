# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_inc.h

## Purpose
This small aggregation header imports the Vega20 register offset and mask definitions needed by the PowerPlay hardware-manager code. It centralizes includes for thermal, MP, and NBIO register blocks so implementation files can use SOC15 register access macros with Vega20-specific register names and fields.

## Important APIs/Data Structures
- Includes `asic_reg/thm/thm_11_0_2_offset.h` and `asic_reg/thm/thm_11_0_2_sh_mask.h` for thermal and fan-control registers such as `mmCG_FDO_CTRL*`, `mmTHM_THERMAL_INT_*`, and thermal status masks.
- Includes `asic_reg/mp/mp_9_0_offset.h` and `asic_reg/mp/mp_9_0_sh_mask.h` for MP/SMU-related register definitions.
- Includes `asic_reg/nbio/nbio_7_4_offset.h` and `asic_reg/nbio/nbio_7_4_sh_mask.h` for NBIO/PCIe-facing register definitions.

## Control Flow
There is no runtime control flow. The preprocessor expands this header into source files that need hardware register names and field masks.

## Dependencies
The header depends entirely on generated or maintained ASIC register definition headers for Vega20-era THM, MP, and NBIO blocks. It assumes those headers define the register symbols used by `vega20_hwmgr.c`, `vega20_powertune.c`, and `vega20_thermal.c`.

## Integration Points
The direct integration point is compile-time access to SOC15 register macros. Thermal code uses it for fan PWM/RPM and interrupt programming; hwmgr code uses related masks for direct PCIe and voltage telemetry reads; powertune includes it for consistency with other Vega20 helpers even though its direct register use is minimal.

## Risks
- If register headers change symbol names or target a different IP revision, consumers may either fail to build or access incorrect registers.
- Since this header hides multiple register domains behind one include, source files may gain broader register dependencies than necessary.
- It provides no type safety around register fields; correctness depends on matching register block, instance, field, and unit assumptions in callers.

## Test/Build Signals
The primary signal is successful compilation of Vega20 PowerPlay files that use SOC15 register names. Runtime signals include correct fan PWM/RPM behavior, thermal interrupt programming, PCIe link reporting, and voltage telemetry reads without register access faults.
