# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/d71/d71_component.c

## Purpose
This file maps D71 hardware blocks to generic Komeda components and implements per-component register programming, validation, disable, and debug dump callbacks. It is the chip-specific executor for layers, writeback layers, compositor, scaler, splitter, merger, image processor, and timing controller.

## Important APIs/data structures
Exported APIs are `d71_probe_block()`, `d71_pipeline_funcs`, and `d71_dump()`. Major callback tables are `d71_layer_funcs`, `d71_wb_layer_funcs`, `d71_compiz_funcs`, `d71_scaler_funcs`, `d71_splitter_funcs`, `d71_merger_funcs`, `d71_improc_funcs`, and `d71_timing_ctrlr_funcs`. Internal helpers translate block IDs (`get_resources_id()`), valid inputs (`get_valid_inputs()`), rotation/AFBC controls, input IDs, and register dump reads.

## Control flow
During resource enumeration, `d71_probe_block()` switches on block type and either records base block addresses or initializes a generic Komeda component with D71 callbacks. During atomic commits, generic pipeline update calls each active component's `update()` callback; D71 code writes input IDs, sizes, pixel addresses, formats, AFBC crop/payload fields, scaler phases, compositor blending state, IPS color/gamma/CTM fields, and timing-controller mode registers. Disable paths clear enable bits and input IDs.

## Dependencies
The file depends on `d71_dev.h`, register definitions from `d71_regs.h`, generic KMS/pipeline/framebuffer/color structures, DRM framebuffer format metadata, and `malidp_io.h`.

## Integration points
It integrates with `komeda_component_add()` for resource creation and with generic atomic private states such as `komeda_layer_state`, `komeda_scaler_state`, `komeda_compiz_state`, and `komeda_improc_state`. Debugfs register dumping calls `d71_dump()` and component `dump_register()` callbacks.

## Risks
Register programming is stateful and block-specific; wrong input IDs or stale changed-input masks can leave broken data flow. Layer validation contains AFBC and wide-YUV alignment restrictions that must match hardware. Scaler phase math has integer precision and split-image edge cases. Timing programming assumes adjusted DRM mode values are already validated.

## Test/build signals
Build signals are successful resolution of all D71 component callbacks. Runtime signals include successful block enumeration, correct plane display for linear/AFBC/YUV buffers, scaling and split paths without artifacts, writeback completion, and debugfs dumps showing expected register updates.
