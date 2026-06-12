# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h

## Purpose
`smu10_inc.h` is a register-include aggregation header for SMU10 hardware-manager code. It pulls together MP, NBIO, and THM register offset/default/mask headers and defines one DDI PHY status index.

## Important APIs/data structures
- Includes MP 10.0 default, offset, and shift/mask register headers.
- Includes NBIO 7.0 default, offset, and shift/mask register headers.
- Includes THM 10.0 default, offset, and shift/mask register headers.
- Defines `ixDDI_PHY_GEN_STATUS` as `0x3FCE8`.

## Control flow
There is no runtime control flow. The file only supplies compile-time register definitions to SMU10 code.

## Dependencies
All dependencies are generated or maintained ASIC register headers under `asic_reg`. Consumers rely on these includes for `RREG32_SOC15()` register names and bit masks used by SMU10 power and thermal code.

## Integration points
`smu10_hwmgr.h` includes this file, making register definitions available to `smu10_hwmgr.c` and any other SMU10 backend users. The direct `ixDDI_PHY_GEN_STATUS` define supports display PHY status access paths outside the standard generated include set.

## Risks
Incorrect register-generation headers or ASIC-generation mismatch can break register reads and writes at compile time or runtime. Because this is a broad include aggregator, changes can affect many SMU10 compilation units indirectly.

## Test/build signals
Build failures for missing register symbols are the main signal. Runtime validation should include thermal register reads and any code path that accesses DDI PHY status or NBIO/MP fields through these definitions.
