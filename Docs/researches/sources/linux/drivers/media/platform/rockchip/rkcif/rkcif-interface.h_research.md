# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-interface.h

## Purpose
This header declares the generic CIF interface-subdevice operations used by DVP and MIPI capture modules.

## Important APIs/data structures
It exposes `rkcif_interface_register()`, `rkcif_interface_unregister()`, and `rkcif_interface_find_input_fmt()`. All operate on `struct rkcif_device` and `struct rkcif_interface` from `rkcif-common.h`.

## Control flow
No executable flow is present. The declared register/unregister functions let capture modules add or remove bridge subdevices. The format lookup helper lets capture code map active media-bus codes from subdevice state to hardware register format values.

## Dependencies
It includes `rkcif-common.h`, tying the header to shared CIF state and input-format descriptors.

## Integration points
`rkcif-capture-dvp.c` and `rkcif-capture-mipi.c` call the declared registration and lookup helpers. `rkcif-interface.c` supplies definitions.

## Risks
The lookup helper's `ret_def` behavior is part of the API contract: callers that pass true silently fall back to the first format. Hardware programming paths that need strict validation must pass false.

## Test/build signals
Compilation should verify declarations match definitions. Runtime signals are successful interface registration and correct format rejection/fallback in stream start and subdevice format negotiation.
