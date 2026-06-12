# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h

## Purpose
`vega12_inc.h` is a narrow register-include aggregator for Vega12 hardware-manager code. It centralizes SOC15 register offset, default, and shift/mask headers for thermal, MP, GC, and NBIO blocks used by the Vega12 power-management sources.

## Important APIs/data structures
- This file declares no functions or data structures.
- It exposes register symbols and field masks by including:
  - THM 9.0 defaults, offsets, and shift/mask definitions.
  - MP 9.0 offsets and shift/mask definitions.
  - GC 9.2.1 offsets and shift/mask definitions.
  - NBIO 6.1 offsets and shift/mask definitions.

## Control flow
- There is no runtime control flow.
- Compile-time inclusion makes macros such as thermal interrupt registers, thermal status fields, PCIe/NBIO fields, and related SOC15 register identifiers available to files that include this header.

## Dependencies
- Depends on generated or maintained ASIC register headers under `asic_reg/`.
- Consumers also need SOC15 register access helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, `REG_SET_FIELD()`, or block-specific register read macros from other headers.

## Integration points
- `vega12_hwmgr.c` includes this file for PCIe and ASIC register constants used in current PCIe link reporting and other hardware-manager paths.
- `vega12_thermal.c` includes this file for thermal status and thermal interrupt register fields.
- Any change to included register header paths or generated names will directly affect compilation of Vega12 PM code.

## Risks
- Because this header re-exports many macros globally, symbol changes in generated ASIC headers can create compile failures far from the direct include.
- Accidentally including a wrong IP version would compile some names but direct reads/writes to incorrect registers.
- It provides no abstraction or type checking; correctness depends on each caller pairing the right register macro with the right SOC15 block and instance.

## Test/build signals
- The primary signal is successful kernel compilation of Vega12 PowerPlay sources that reference THM, MP, GC, and NBIO macros.
- Runtime validation comes from register-backed features that depend on these macros, especially thermal reads/alerts and PCIe link speed/width reporting.
