# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispccdc.h

## Purpose
Declares the CCDC submodule interface and private state for the OMAP3 ISP driver. It defines CCDC inputs, outputs, pads, stop/event bits, LSC request state, and the exported lifecycle/ISR helpers used by the ISP core.

## Important APIs/data structures
- `enum ccdc_input_entity` identifies no input, parallel, CSI2A, CCP2B, or CSI2C inputs.
- Output bitmasks are `CCDC_OUTPUT_MEMORY`, `CCDC_OUTPUT_PREVIEW`, and `CCDC_OUTPUT_RESIZER`.
- Pad constants define sink, output formatter source, video-port source, and total pad count.
- `struct ispccdc_fpc` stores faulty-pixel table CPU/DMA address and pixel count.
- `enum ispccdc_lsc_state`, `struct ispccdc_lsc_config_req`, and `struct ispccdc_lsc` model queued, active, and freeing LSC table configurations.
- `struct isp_ccdc_device` is the submodule state object embedded in `struct isp_device`.
- Public prototypes cover init/cleanup, entity register/unregister, busy query, ISR dispatch, context restore, and max-rate calculation.

## Control flow
- The header itself has no runtime logic. Its stop bits and event bits drive the state machine implemented in `ispccdc.c`, especially VD0/VD1/LSC_DONE stop completion.
- The pad and output constants are used during media link setup and stream configuration to select active CCDC routing.

## Dependencies
Includes public OMAP3 ISP userspace definitions from `linux/omap3isp.h`, workqueue support, and local `ispvideo.h`. It forward declares `struct isp_device` for lifecycle APIs.

## Integration points
Included by `isp.h`, `isp.c`, and `ispccdc.c`. Other ISP modules and the core rely on these declarations to embed the CCDC, call its ISR from the shared ISP IRQ handler, restore context after power transitions, and query busy/max-rate state.

## Risks
`struct isp_ccdc_device` exposes many fields shared between ioctl, interrupt, stream, and media-link paths, so locking rules must be respected by implementation code. Stop/event bit values are combined arithmetically in the state machine; changing them can break stop sequencing. Output bitmasks encode a single-output policy enforced in code.

## Test/build signals
Compilation validates all core and CCDC users against this contract. Runtime signals include correct CCDC media pad setup, stream stop wakeups through the waitqueue, LSC workqueue cleanup, and ISR calls from the core using the declared API.
