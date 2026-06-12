# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_init.c

## Purpose
This file constructs the DCN 3.0 hardware sequencer tables. It upgrades DCN20/DCN21 behavior with DCN30 init, color, writeback, metadata, MALL, debug, and bandwidth hooks.

## Important APIs/Data Structures
The constructor is `dcn30_hw_sequencer_construct(struct dc *dc)`. `dcn30_funcs` installs DCN30 public hooks for gamut remap, init, infoframes, writeback, dmdata engine, idle power optimization, MALL fit, hardware release, pattern generation, pending updates, and underflow debug. `dcn30_private_funcs` installs DCN30 input/output transfer and blend-LUT behavior plus writeback tree programming.

## Control Flow
Construction is a two-table assignment to `dc->hwss` and `dc->hwseq->funcs`. Runtime dispatch happens through those function pointers after initialization.

## Dependencies
It includes DCE110, DCN10, DCN20, DCN21, and DCN30 HWSEQ headers. DCN21 functions remain in use for ABM/backlight and pipe setup.

## Integration Points
DCN30 resource construction calls this file. DCN301 and DCN302/303 constructors either reuse this table wholesale or call this constructor and override a small subset of private functions.

## Risks
The table mixes multiple generation implementations. Incorrect inheritance can affect power management, ABM, color, writeback, or link behavior. New public hooks such as MALL and hardware release must be safe for callers to invoke only when present.

## Test/Build Signals
Build catches missing declarations and incompatible function pointer types. Runtime signals include DCN30 boot, writeback, HDR/dmdata, MALL, color transforms, infoframes, underflow diagnostics, and bandwidth preparation.
