# Research: sources/linux/drivers/gpu/drm/tilcdc/tilcdc_encoder.c

## Purpose
Creates the tilcdc DRM encoder and attaches the single downstream bridge/connector chain described in device tree.

## Important APIs/Data Structures
Public API is `tilcdc_encoder_create`. Private helper `tilcdc_attach_bridge` sets `possible_crtcs`, attaches a bridge without creating a legacy connector, initializes a bridge connector, attaches the encoder, and stores the connector in driver-private state.

## Control Flow
`tilcdc_encoder_create` asks DRM OF helpers for a bridge at port 0 endpoint 0. If absent, it returns success with no connector; other errors propagate. With a bridge, it allocates a simple encoder and calls the attach helper.

## Dependencies
Uses OF graph, DRM bridge, bridge connector, OF bridge lookup, simple encoder allocation, and tilcdc private state.

## Integration Points
Called from `tilcdc_drv.c` probe after CRTC creation. Probe later checks `priv->connector` and defers if none was found.

## Risks
Only a single CRTC/bridge path is supported. A missing bridge is not an immediate error, so caller must enforce connector presence. Bridge attach flags must match downstream expectations.

## Test/Build Signals
Runtime success is connector creation and encoder attachment. Probe deferral with "no encoders/connectors found" indicates missing or not-ready downstream display nodes.
