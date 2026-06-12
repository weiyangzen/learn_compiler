# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_device_access.c

## Purpose
This file implements the CSS device-access shim. It stores the environment-provided hardware access callbacks and routes typed 8/16/32/64-bit and bulk load/store operations through those callbacks.

## Important APIs/Data Structures
Implemented APIs are `ia_css_device_access_init`, `ia_css_device_load_uint8`, `ia_css_device_load_uint16`, `ia_css_device_load_uint32`, `ia_css_device_load_uint64`, `ia_css_device_store_uint8`, `ia_css_device_store_uint16`, `ia_css_device_store_uint32`, `ia_css_device_store_uint64`, `ia_css_device_load`, `ia_css_device_store`. The important state is the static `fw_access` pointer to `struct ia_css_hw_access_env`, whose `load_*`, `store_*`, `load`, and `store` callbacks perform the actual hardware access.

## Control Flow
`ia_css_device_access_init()` records the callback table supplied by the CSS environment. Each typed load/store asserts that `fw_access` is present, then forwards the address and value or byte count to the matching callback. Bulk load and store follow the same pattern for arbitrary byte ranges.

## Dependencies
The direct dependencies are `ia_css_device_access.h`, `type_support.h`, `system_local.h`, `ia_css_env.h`, `assert_support.h`. The implementation relies on CSS type support, system-local address types, the environment callback contract, and assertion support.

## Integration Points
Higher-level CSS register, memory, ISP, SP, MMU, and device helpers use this access layer instead of calling platform MMIO functions directly. Platform code installs the actual operations during CSS initialization.

## Risks
The static callback pointer is a global dependency; using access functions before initialization will hit assertions or invalid callbacks. Incorrect callback implementations can corrupt MMIO/device memory. The shim does not add range checking, so safety is delegated to callers and the environment backend.

## Test/Build Signals
Build requires the environment and type headers to agree on callback signatures. Tests should initialize with mock callbacks, verify each typed width and bulk path forwards the exact address/count/value, and exercise uninitialized access under assertion-enabled builds.
