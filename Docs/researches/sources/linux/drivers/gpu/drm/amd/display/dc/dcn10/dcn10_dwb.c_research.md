# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_dwb.c

## Purpose
This file implements the DCN1 display writeback controller vtable with basic capability reporting, enable, disable, and construction logic.

## Important APIs/Data Structures
The local operations are `dwb1_get_caps()`, `dwb1_enable()`, and `dwb1_disable()`, grouped in `dcn10_dwbc_funcs`. The exported constructor is `dcn10_dwbc_construct()`. Data flows through the generic `struct dwbc`, `struct dwb_caps`, and the DCN10 wrapper `struct dcn10_dwbc`.

## Control Flow
Capability reporting fills a `dwb_caps` record with DCN1.0 version, two pipes, DWB support, WBSCL support, and no OGAM/OCSC. Enable first calls the generic disable hook to reset state, disables several power-gating bits, then sets `WB_ENABLE`. Disable turns off frame capture, clears `WB_ENABLE`, toggles soft reset, and restores power gating.

## Dependencies
The file depends on `reg_helper`, `resource.h`, `dwb.h`, and `dcn10_dwb.h` register tables, masks, and container conversion.

## Integration Points
Resource construction attaches `dcn10_dwbc_funcs` to each `dwbc` instance. Higher layers call the generic DWB interface and receive only minimal DCN1 behavior; update, stereo, new-content, warmup, and scaler callbacks are null here.

## Risks
`dwb1_enable()` ignores the parameter payload, so callers cannot configure conversion or buffers through this implementation. The disable-then-enable sequence assumes the callback table is initialized before enable. Register power-gating fields must match the supplied tables.

## Test/Build Signals
Build validates the register field names. Runtime signals are successful capability query, stable WB enable/disable toggling, no stuck soft reset, and no writes through null optional callbacks.
