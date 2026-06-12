# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_encoder.c

## Purpose
This file creates DRM encoders for RZ/G2L DU outputs and attaches them to panels or bridge chains discovered from device tree.

## Important APIs and Data Structures
The public function is `rzg2l_du_encoder_init()`. Internal helpers include `rzg2l_du_encoder_count_ports()` and the encoder mode-valid helper. `struct rzg2l_du_encoder` stores the selected `enum rzg2l_du_output`.

## Control Flow
For DPAD0 with a single port, initialization treats the endpoint entity as a panel and wraps it in a DPI panel bridge. Otherwise it finds an OF bridge. It allocates a managed encoder, records the output, adds helper callbacks, attaches the bridge without creating a connector, creates a bridge connector for the chain, and attaches the connector to the encoder. Mode validation caps DPAD0 at 83.5 MHz.

## Dependencies
It depends on OF graph helpers, DRM bridge, bridge connector, panel, and atomic helper APIs, plus local output names and enums.

## Integration Points
KMS endpoint discovery calls this file for every valid output route. The resulting encoder's `possible_crtcs` and clone masks are filled later by KMS.

## Risks
The DPAD panel heuristic depends on counting ports and can misclassify unusual DT layouts. Bridge absence returns probe defer. The DPAD clock cap is output-specific and must track hardware limits.

## Test and Build Signals
Runtime signals include panel bridge creation for single-port DPAD nodes, bridge attachment for DSI/other bridge chains, connector creation, and rejection of DPAD modes above 83.5 MHz.
