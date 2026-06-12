# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia_bw.h

## Purpose
`link_dp_dpia_bw.h` declares the USB4 DPIA bandwidth allocation interface and the aggregation data used to validate DP tunnel bandwidth across host routers.

## Important APIs/Data Structures
The header defines `enum bw_type` with estimated, allocated, and invalid host-router bandwidth categories. `struct usb4_router_validation_set` stores validation state for one router: validity, connection-manager ID, DPIA count, required, allocated, estimated, and remaining bandwidth. Exported functions cover allocation-mode enablement, per-stream allocation, plug/unplug allocation handling, DP overhead calculation, allocation-status IRQ handling, and tunnel-bandwidth validation.

## Control Flow
The header itself has no executable logic. Its comments describe the intended high-level sequence: enable USB4 DP bandwidth allocation mode, allocate peak bandwidth on plug or clear on unplug, allocate stream-required bandwidth after mode decisions, and validate aggregate router capacity before accepting a DPIA configuration.

## Dependencies
It includes `link_service.h`, which provides `struct dc_link`, `struct dc_validation_dpia_set`, and related display-core types. The implementation depends on DPCD helpers, but those are intentionally hidden from header users.

## Integration Points
Consumers include DPIA detection/configuration code, HPD IRQ handling for tunnel status bits, and validation paths that need to account for shared USB4 router capacity. `link_dpia_get_dp_overhead` bridges MST bandwidth accounting into DPIA validation.

## Risks
The public API exposes bandwidth values as `int` or `uint32_t` Kbps values without unit enforcement in the type system. Callers must only invoke allocation APIs when link capabilities indicate USB4 DP bandwidth allocation support. Router validation depends on complete `dc_validation_dpia_set` input and valid tunnel settings.

## Test/Build Signals
Build validation catches struct and prototype mismatch. Runtime validation should exercise single-DPIA and multi-DPIA router cases, allocation failure/status IRQ handling, zero-bandwidth unplug behavior, and MST overhead inclusion.
