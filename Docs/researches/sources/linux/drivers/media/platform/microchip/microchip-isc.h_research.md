# Research: sources/linux/drivers/media/platform/microchip/microchip-isc.h

## Purpose
This header defines the shared data model and exported interfaces for Microchip ISC/XISC drivers. It is the contract between common code, clock/scaler helpers, and SoC-specific front ends.

## Important APIs/data structures
Important structures include `isc_clk`, `isc_buffer`, `isc_subdev_entity`, `isc_format`, `fmt_config`, `isc_ctrls`, `isc_reg_offsets`, and `isc_device`. `isc_device` owns regmap, clocks, V4L2/video/vb2 objects, DMA queue state, active formats/configs, controls, locks, pipeline regmap fields, subdevice entities, product callbacks, format tables, media-controller objects, and scaler subdevice state.

## Control flow
The header declares common lifecycle and integration functions: interrupt handling, pipeline/clock initialization, subdevice cleanup, scaler setup, media-controller setup, and format lookup. SoC drivers fill `isc_device` fields before invoking common initialization.

## Dependencies
The header includes clock-provider, platform-device, V4L2 controls/devices, and vb2 DMA-contiguous headers. It also references register constants such as histogram modes via the companion register header.

## Integration points
Product drivers provide `config_dpc`, `config_csc`, `config_cbc`, `config_cc`, `config_gam`, `config_rlp`, `config_ctrls`, and `adapt_pipeline` hooks. Common code uses those hooks to apply SoC-specific pipeline behavior without duplicating V4L2 and vb2 logic.

## Risks
`isc_device` is broad and shared across IRQ, workqueue, vb2, PM, and media-controller paths; field ownership must stay clear. Product callbacks are mandatory for common paths, so missing initialization can crash at stream configuration time. Locking fields (`lock`, `awb_mutex`, `awb_lock`, `dma_queue_lock`) protect different domains and should not be interchanged.

## Test/build signals
Build coverage comes from both ISC front ends and common objects. Runtime signals include successful SoC driver probe, common media initialization, clock cleanup, scaler registration, and stable streaming/interrupt behavior using a fully initialized `isc_device`.
