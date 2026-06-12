# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_irq_handler.h

## Purpose
`link_dp_irq_handler.h` declares the DisplayPort HPD RX IRQ handling surface for link-loss parsing, HPD IRQ data reads, IRQ admission policy, link-loss recovery, and top-level short-pulse handling.

## Important APIs/Data Structures
The exported functions are `dp_parse_link_loss_status`, `dp_should_allow_hpd_rx_irq`, `dp_handle_link_loss`, `dp_read_hpd_rx_irq_data`, and `dp_handle_hpd_rx_irq`. They operate on `struct dc_link`, `union hpd_irq_data`, and optional output booleans for link loss and deferred work.

## Control Flow
The header has no executable flow. The prototype set communicates the expected IRQ pipeline: read DPCD IRQ data, decide whether handling is allowed, parse link loss, recover the link if needed, and return whether downstream detection or deferred work remains.

## Dependencies
It includes `link_service.h` for link and IRQ data types. Implementation dependencies are intentionally hidden from callers.

## Integration Points
This header is used by hotplug/IRQ dispatch code and by capability verification code that reads HPD IRQ data after training to check whether a trained link immediately reports loss. It also exports `dp_handle_link_loss` for direct recovery paths.

## Risks
The header exposes low-level functions that can be called out of order. For example, parsing link loss requires valid `hpd_irq_data` and current link settings. `dp_handle_hpd_rx_irq` has output parameters that may be null, so callers must understand which return channel they need.

## Test/Build Signals
Compile-time checks confirm alignment with `link_dp_irq_handler.c`. Runtime signals include correct short-pulse handling for link loss, MST sideband readiness, automated tests, replay/PSR recovery, and USB4 tunneling IRQs.
