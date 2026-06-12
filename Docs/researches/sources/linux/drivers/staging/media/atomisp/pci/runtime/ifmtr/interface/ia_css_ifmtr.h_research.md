# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/ifmtr/interface/ia_css_ifmtr.h

## Purpose
This header declares input formatter runtime helpers for Bayer-order crop adjustment and formatter configuration from stream and binary descriptions.

## Important APIs/data structures
It exposes `ifmtr_set_if_blocking_mode_reset`, `ia_css_ifmtr_lines_needed_for_bayer_order()`, `ia_css_ifmtr_columns_needed_for_bayer_order()`, and `ia_css_ifmtr_configure(struct ia_css_stream_config *config, struct ia_css_binary *binary)`.

## Control flow
Callers query required line/column skips for Bayer order, then call `ia_css_ifmtr_configure()` to compute input formatter A/B configuration and publish it to SP state.

## Dependencies
The header depends on CSS stream public types, binary descriptors, and common type support. Implementation depends on input formatter device APIs and SP configuration hooks.

## Integration points
The stream setup path uses this interface before starting sensor or buffered input so the hardware formatter crops/deinterleaves incoming pixels correctly.

## Risks
The global reset flag controls one-time formatter reset behavior across streams. Incorrect lifecycle management can leave formatter blocking mode stale for later streams.

## Test/build signals
Build should catch stream/binary type drift. Tests should cover all Bayer orders, sensor versus memory input modes, one-pixel/two-pixel-per-clock operation, and `binary == NULL` raw-copy configuration.
