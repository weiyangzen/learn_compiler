# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/pipeline/interface/ia_css_pipeline.h

## Purpose
This header declares the CSS pipeline model: linked stages, per-pipeline frames, SP thread mapping, lifecycle control, stage lookup, and pipeline IO status access.

## Important APIs/data structures
`struct ia_css_pipeline_stage` stores stage number, binary/firmware identity, SP function, binary args, output allocation flags, mode, next pointer, and zoom flag. `struct ia_css_pipeline` stores pipe ID/number, stage list, default frames, DVS delay, port config, execution count, and ISP acquisition policy. `struct ia_css_pipeline_stage_desc` is the creation input. Public APIs cover init/create/destroy/start/stop/clean, stage creation/finalization/lookup, thread map access, and IO status access.

## Control flow
Callers initialize the module, create a pipeline with defaults, append stages from descriptors, finalize stage numbering/ports/zoom, map a pipeline number to an SP thread, start/stop execution, then clean/destroy the stage list.

## Dependencies
The header depends on internal CSS pipeline/public pipe structures and `ia_css_pipeline_common.h`. Implementation depends on frame allocation, SP control, buffer queues, and ISP parameter helpers.

## Integration points
Pipeline stage creation integrates with frame allocation. Start/stop integrates with SP pipeline initialization and PSYS event queues. ISYS CSI RX registration reads pipeline IO status through this interface.

## Risks
`IA_CSS_PIPELINE_NUM_MAX` and SP thread count must align with firmware capacity. Stage descriptors can mix binary, firmware, and SP function semantics, so validation and cleanup paths are important.

## Test/build signals
Tests should cover empty and multi-stage pipelines, auto-allocated output/VF frames, firmware-stage lookup, output-stage lookup, SP thread mapping/unmapping, and start/stop event emission.
