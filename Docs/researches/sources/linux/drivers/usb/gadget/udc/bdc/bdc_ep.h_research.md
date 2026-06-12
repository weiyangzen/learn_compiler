# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc_ep.h

## Purpose
This header declares the endpoint-management API implemented by `bdc_ep.c` for use by BDC core and UDC code.

## Important APIs and Data Structures
It declares `bdc_init_ep()`, `bdc_ep_disable()`, `bdc_ep_enable()`, and `bdc_free_ep()`. These functions operate on `struct bdc` and `struct bdc_ep`, whose definitions come from `bdc.h`.

## Control Flow
There is no runtime control flow in the header. It defines the boundary for endpoint allocation, endpoint enable/disable, and endpoint teardown.

## Dependencies
It assumes including files have visibility into BDC structures, usually through `bdc.h`. The include guard prevents duplicate declarations.

## Integration Points
`bdc_udc.c` uses endpoint initialization, enable, disable, and free operations during UDC registration and teardown. `bdc_core.c` indirectly relies on endpoint initialization through `bdc_udc_init()`.

## Risks
The header comment calls it a debug header even though it is endpoint-facing, which can confuse maintainers. Like `bdc_cmd.h`, it does not include `bdc.h`, so include ordering matters.

## Test and Build Signals
Compile-time type and symbol checks are the main signal. Any mismatch with `bdc_ep.c` definitions or UDC callers should fail the BDC build.
