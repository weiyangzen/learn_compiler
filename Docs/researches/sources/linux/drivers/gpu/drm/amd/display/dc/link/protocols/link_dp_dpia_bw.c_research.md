# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia_bw.c

## Purpose
`link_dp_dpia_bw.c` implements USB4 DP tunnel bandwidth allocation policy for DPIA links. It enables DPTX bandwidth allocation mode, reads allocation granularity and estimated bandwidth, sends requested bandwidth values to DPCD, handles tunneling status IRQ bits, calculates DP tunnel overhead, and validates aggregate bandwidth by USB4 router.

## Important APIs/Data Structures
Public APIs are `link_dpia_enable_usb4_dp_bw_alloc_mode`, `link_dp_dpia_handle_bw_alloc_status`, `dpia_handle_usb4_bandwidth_allocation_for_link`, `link_dp_dpia_allocate_usb4_bandwidth_for_stream`, `link_dpia_get_dp_overhead`, and `link_dpia_validate_dp_tunnel_bandwidth`. Internal helpers manipulate `link->dpia_bw_alloc_config`, including `bw_alloc_enabled`, `allocated_bw`, `estimated_bw`, `bw_granularity`, non-reduced max lane count/rate, and per-sink requested bandwidth. `struct usb4_router_validation_set` aggregates multiple DPIA links by connection-manager ID.

## Control Flow
Enablement writes `DPTX_BW_ALLOCATION_MODE_CONTROL`, retrieves bandwidth configuration, optionally overwrites reported link cap from non-reduced tunnel values, marks allocation enabled, and can issue a zero-allocation patch. Allocation requests convert requested Kbps into a DPCD register value using granularity, round up for fractional units, clamp to estimated bandwidth, update `allocated_bw`, and write `REQUESTED_BW`. IRQ handling reacts to succeeded, failed, granularity-changed, and estimated-bandwidth-changed bits, then clears the status register. Validation iterates DPIA validation sets, rounds requirements to each link's granularity, groups by `cm_id`, and compares required bandwidth against estimated or allocated-plus-remaining router capacity.

## Dependencies
The file includes `link_dp_dpia_bw.h`, `link_dpcd.h`, and `dc_dmub_srv.h`. It uses DPCD read/write helpers, DP tunneling register constants, `dc_link_get_link_cap`, MST bandwidth assumptions, and logging macros through `link->ctx->logger`.

## Integration Points
This file is used after `link_dp_dpia.c` has populated USB4 tunneling capability bits. `link_dp_irq_handler.c` calls `link_dp_dpia_handle_bw_alloc_status` on tunneling IRQs. Stream/link validation calls `link_dpia_validate_dp_tunnel_bandwidth`, while commit paths can allocate per-link or per-stream tunnel bandwidth.

## Risks
The request conversion divides by `bw_granularity`, so zero granularity is explicitly guarded. Rounding can request more than the nominal stream bandwidth and then clamp to estimated bandwidth. Router aggregation assumes `cm_id` groups are sufficient and breaks out on invalid input, so malformed validation sets may skip later entries. Allocation failure handling immediately requests estimated bandwidth, which can mask a failed lower request.

## Test/Build Signals
Build signals include availability of USB4 DP tunneling DPCD constants and `dc_validation_dpia_set`. Runtime signals include successful writes to bandwidth allocation mode, nonzero granularity, updated estimated bandwidth on IRQ, and validation returning false when grouped required bandwidth exceeds router capacity.
