# Research: sources/linux/drivers/media/platform/microchip/microchip-isc-scaler.c

## Purpose
This file implements a V4L2 subdevice entity representing the ISC scaler/cropping stage. It exposes sink and source pads between the camera subdevice and the video capture node.

## Important APIs/data structures
The scaler uses `isc->scaler_sd`, `isc->scaler_pads`, and `isc->scaler_format[]`. Pad ops implement mbus-code enumeration, get/set format, and crop selection. Exported functions are `isc_scaler_init` and `isc_scaler_link`.

## Control flow
Initialization creates the subdevice, configures sink/source pads, sets default formats to the controller's first supported input format at maximum size, initializes media pads, and registers the subdevice with the ISC V4L2 device. Format setting allows sink changes, aligns dimensions to at least 16 pixels, propagates to the source pad, and clamps source dimensions to ISC maximum width/height. Link setup connects the current sensor pad to scaler sink and scaler source to the video entity.

## Dependencies
The file depends on media entity APIs, V4L2 subdev APIs, and format lookup through `isc_find_format_by_code`. It uses limits and format lists populated by the SoC-specific ISC driver.

## Integration points
The common media-controller initialization calls `isc_scaler_init`, and async completion calls `isc_scaler_link` after a camera subdevice has bound. This entity is part of the immutable capture pipeline.

## Risks
Source-pad format is fixed from sink state and clamped, so users must inspect crop/selection results to see actual output dimensions. The sink allows very large try dimensions before source clamping. Media links are immutable, so graph topology errors must be caught at probe/bind time.

## Test/build signals
Build signal is `microchip-isc-common.o`. Runtime signals include a registered `microchip_isc_scaler` subdevice, correct sink/source format propagation, crop bounds matching the clamped source size, and successful immutable media links.
