# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/pipeline/interface/ia_css_pipeline_common.h

## Purpose
This header defines the shared SP-stage function enum used by pipeline stage descriptions.

## Important APIs/data structures
`enum ia_css_pipeline_stage_sp_func` defines `IA_CSS_PIPELINE_RAW_COPY`, `IA_CSS_PIPELINE_BIN_COPY`, `IA_CSS_PIPELINE_ISYS_COPY`, and `IA_CSS_PIPELINE_NO_FUNC`. `IA_CSS_PIPELINE_NUM_STAGE_FUNCS` records the number of real SP stage function entries.

## Control flow
The enum is consumed when creating pipeline stages to decide whether a stage represents a special SP function or an ISP/firmware stage.

## Dependencies
The header has no external dependencies beyond C enum support.

## Integration points
`ia_css_pipeline.h` embeds the enum in `struct ia_css_pipeline_stage` and `struct ia_css_pipeline_stage_desc`. `pipeline.c` validates stage descriptors using `IA_CSS_PIPELINE_NO_FUNC`.

## Risks
Enum numeric values are part of the host/SP contract. Changing order or count without corresponding SP-side updates can misroute stage functions.

## Test/build signals
Build coverage should catch users of removed enum names. Tests should verify raw-copy, binary-copy, ISYS-copy, and no-function descriptors produce the expected stage behavior.
