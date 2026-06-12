# Research: sources/linux/drivers/staging/media/deprecated/atmel/atmel-sama5d2-isc.c

## Purpose
`atmel-sama5d2-isc.c` is the deprecated platform driver for the SAMA5D2 Image Sensor Controller. It supplies SAMA5D2-specific formats, register offsets, pipeline masks, gamma tables, color processing hooks, device-tree parsing, probe/remove, and runtime PM around the common ISC base.

## Important APIs/data structures
- `sama5d2_controller_formats` lists V4L2 output formats the controller can produce.
- `sama5d2_formats_list` maps supported input fourccs to media bus codes, PFE bus-width settings, and Bayer order.
- Product hooks configure CSC, CBC, CC, contrast controls, RLP mode adaptation, and pipeline masking.
- `isc_sama5d2_gamma_table` provides three gamma curves.
- `atmel_isc_probe()` and `atmel_isc_remove()` are the platform lifecycle callbacks.

## Control flow
Probe allocates `isc_device`, maps registers, creates regmap, requests IRQ with `atmel_isc_interrupt`, fills product hook pointers, offsets, format tables, DMA burst configuration, max dimensions, and mandatory ISPCK flag, then initializes pipeline fields, hclock, ISC clocks, V4L2 device, and endpoint notifiers. Device-tree parsing creates one `isc_subdev_entity` per endpoint and records PFE polarity/BT.656 flags. After async notifier registration, runtime PM is enabled, ISPCK is prepared, ISPCK rate is set to hclock, and the hardware version is logged. Remove disables PM, cleans subdev notifiers, unregisters V4L2, disables clocks, and cleans clock registrations.

## Dependencies
The file depends on the common base/clock exports, local register/header definitions, platform/OF graph APIs, regmap MMIO, V4L2 fwnode/subdev APIs, common clock, PM runtime, and the SAMA5D2 device-tree compatible string `atmel,sama5d2-isc`.

## Integration points
It links platform hardware into `atmel-isc-base.c` by populating `struct isc_device` hooks and tables. It binds external camera sensors through V4L2 async notifiers and exposes capture through the common V4L2 node registered after async completion.

## Risks
Probe error labels mix clock cleanup and ISPCK cleanup paths; changes need careful PM/clock balance review. Format tables and Bayer config must match SAMA5D2 hardware and sensors. ISPCK is mandatory and rate-coupled to hclock, so clock tree errors can prevent probe. The driver is deprecated and scheduled for removal.

## Test/build signals
Build with `CONFIG_VIDEO_ATMEL_ISC`. Runtime signals include successful probe on `atmel,sama5d2-isc`, version log, sensor async bind, video node registration, correct enumeration of SAMA5D2 formats, and streaming with DMA interrupts.
