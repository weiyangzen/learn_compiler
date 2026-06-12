# Research: sources/linux/drivers/gpu/drm/i915/intel_mchbar_regs.h

## Purpose
This header defines i915-visible MCHBAR mirror MMIO register offsets and bit fields for memory-controller, DRAM, power, thermal, frequency, and reset-related state used by display, GT, power, and virtualization code.

## Important APIs/Data Structures
- Base offsets: `MCHBAR_MIRROR_BASE` and `MCHBAR_MIRROR_BASE_SNB`.
- Stolen memory registers: `CTG_STOLEN_RESERVED`, `ELK_STOLEN_RESERVED`.
- DRAM/channel registers: `DCC`, `DCC2`, `MAD_DIMM_C*`, `SKL_MAD_*`, and associated rank/width/size/type masks.
- Clock/frequency/power registers: `CLKCFG`, `PCU_PACKAGE_POWER_SKU`, `PCU_PACKAGE_POWER_SKU_UNIT`, `GEN6_GT_PERF_STATUS`, `GEN6_RP_STATE_*`, `GEN10_FREQ_INFO_REC`.
- Thermal and latency registers: `PCU_PACKAGE_TEMPERATURE`, `MLTR_ILK`, `MCH_SSKPD`.
- Platform-specific fields for BXT, DG1, SKL, ICL, HSW, and related generations.

## Control Flow
This header has no executable flow. It supplies symbolic register definitions consumed by code that reads MCHBAR mirror state or validates platform memory/power configuration.

## Dependencies
- `i915_reg_defs.h` supplies `_MMIO`, `REG_GENMASK`, `REG_FIELD_PREP`, and related register macros.
- Consumers supply uncore or MMIO read/write operations.

## Integration Points
- Clock-gating code reads `MCH_SSKPD` to warn about problematic memory watermark setup.
- GVT MMIO table includes MCHBAR mirror ranges for virtualization snapshots.
- Memory, power, and display code elsewhere can use DRAM and package power masks to derive bandwidth, frequency, or thermal information.

## Risks
- Register layouts differ by platform; using a field on the wrong generation can produce invalid interpretation.
- Comments warn that Haswell `D_COMP_HSW` has special access requirements before use.
- Many fields are raw bit definitions with no type safety.
- Mirror access limitations differ from real MCHBAR access, including read-only behavior on newer platforms.

## Test/Build Signals
- Macro references compile only if underlying register helpers are available.
- Consumers provide runtime validation, such as clock-gating debug warnings.
