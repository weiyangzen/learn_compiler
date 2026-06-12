# Research: sources/linux/sound/soc/amd/acp/chip_offset_byte.h

## Purpose
This header defines ACP MMIO register offsets and register-address helper macros for ATU, power/reset, external interrupts, I2S/TDM, HS TDM, PDM/WOV, and master-clock generation blocks.

## Important APIs/Data Structures
Important macros include `ACP_EXTERNAL_INTR_ENB()`, `ACP_EXTERNAL_INTR_CNTL()`, `ACP_EXTERNAL_INTR_STAT()`, `ACP_I2S_REG_ADDR()`, ring-buffer/linear-position macros for SP/BT streams, fixed HS register offsets, `ACP_I2STDM_*`, `ACP_BTTDM_*`, `ACP_HSTDM_*`, and `ACP_WOV_*` PDM registers.

## Control Flow
There is no executable control flow. These macros are expanded by hardware init, PCM, I2S, and PDM code to compute MMIO addresses from `struct acp_chip_info` resources and stream direction.

## Dependencies
The interrupt and I2S address macros assume a variable named `chip` or `acp_adata` with `base` and `rsrc` fields compatible with `struct acp_chip_info`.

## Integration Points
`amd.h` includes this header and exposes its macros to the ACP subset. `acp-platform.c`, `acp-pdm.c`, generation resume paths, and hardware ops use these offsets to program runtime state.

## Risks
Offset mistakes directly program the wrong hardware registers. Some macros rely on caller variable naming and resource fields, making refactors fragile. Fixed HS offsets and resource-adjusted SP/BT offsets must remain consistent with each ACP generation.

## Test/Build Signals
Build validation catches only syntax and missing-field errors. Runtime signals include working interrupts, correct PCM pointer counters, successful PDM capture, and absence of hardware timeouts from misprogrammed registers.
