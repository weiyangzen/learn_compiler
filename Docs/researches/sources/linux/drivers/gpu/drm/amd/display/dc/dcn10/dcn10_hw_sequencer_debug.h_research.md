# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_hw_sequencer_debug.h

## Purpose
This header exposes the DCN10 hardware sequencer debug entry points for clearing status bits and collecting hardware state text.

## Important APIs/Data Structures
It forward-declares `struct dc` and declares `dcn10_clear_status_bits()`, `dcn10_log_hw_state()`, and `dcn10_get_hw_state()`. `dcn10_get_hw_state()` takes a destination buffer, buffer size, and block mask.

## Control Flow
There is no executable control flow. The header is a small contract between debug callers and the DCN10 debug implementation.

## Dependencies
It includes `core_types.h` for display core types such as `struct dc_log_buffer_ctx`, and relies on the DCN10 implementation file for definitions.

## Integration Points
Hardware sequencer, debugfs, or logging code can include this file to collect masked hardware state or clear underflow status bits.

## Risks
The header declares `dcn10_log_hw_state()`, but the listed implementation file only defines `dcn10_get_hw_state()` and clear helpers. The symbol may be defined elsewhere or can become a link risk if referenced without a definition in the build.

## Test/Build Signals
Compilation of includers validates prototypes. Link tests should ensure every declared function referenced by users has a definition in the selected build configuration.
