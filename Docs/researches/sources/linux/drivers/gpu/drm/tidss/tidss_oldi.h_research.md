# Research: sources/linux/drivers/gpu/drm/tidss/tidss_oldi.h

## Purpose
Declares OLDI initialization/deinitialization and shared constants for TIDSS OLDI transmitter handling.

## Important APIs/Data Structures
Defines OLDI graph port IDs, IO control register offsets, power-down bit helpers, bandgap bit, and `enum tidss_oldi_link_type` covering unsupported, single, clone, secondary clone, dual-link, and secondary dual-link modes. Public APIs are `tidss_oldi_init` and `tidss_oldi_deinit`.

## Control Flow
No executable flow exists. The implementation uses these constants while parsing device tree and programming OLDI power control.

## Dependencies
Includes `tidss_drv.h` for `struct tidss_device` and TIDSS constants.

## Integration Points
Used by the platform driver for OLDI lifecycle and by the OLDI implementation for graph and power definitions.

## Risks
Link-type enum values drive topology decisions; incorrect mode interpretation can register the wrong bridge or power the wrong transmitter. Register offsets are syscon-specific.

## Test/Build Signals
Compile validates references. Runtime signals are successful OLDI init/deinit and correct power state transitions during bridge enable/disable.
