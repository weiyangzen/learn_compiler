# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid.h

## Purpose

This header defines the shared Qualcomm CAMSS CSID interfaces, state structures, format metadata, operation tables, pad layout, helper prototypes, and external operation-table declarations used by common and version-specific CSID implementations.

## Important APIs/Data Structures

- Pad constants define one sink pad and four source pads, with `MSM_CSID_MAX_SRC_STREAMS` set to 4.
- `enum csid_testgen_mode` defines disabled and payload/test pattern modes, plus per-generation supported mode counts.
- `struct csid_format_info` stores media bus code, CSI-2 data type, decode format, bits per pixel, and samples per pixel.
- `struct csid_hw_ops` is the hardware abstraction: stream config, testgen config, hardware version, ISR, reset, source-pad code mapping, subdev init, and optional register update.
- `struct csid_subdev_resources` binds lite status, hardware ops, parent ops, and format tables.
- `struct csid_device` stores CAMSS ownership, subdev/pads, MMIO, IRQ, clocks, regulators, completion, testgen state, PHY/VC config, formats, controls, and resources.

## Control Flow

- This header has no runtime flow, but it defines the callback contract used by common code to call version-specific implementations.
- Common initialization fills `struct csid_device`, while selected `struct csid_hw_ops` callbacks program registers during power, stream, reset, and IRQ events.

## Dependencies

- Includes Linux clock and interrupt headers plus media entity, V4L2 controls/device/mediabus/subdev headers.
- Forward-declares `struct camss_subdev_resources` and `struct csid_device` where needed.
- Extern declarations rely on operation tables and format tables provided by the companion CSID source files.

## Integration Points

- Common `camss-csid.c` consumes the structures and prototypes to register entities and manage state.
- Version-specific files export `csid_ops_4_1`, `4_7`, `340`, `680`, `gen2`, and `gen3`.
- CAMSS resource tables choose a `csid_subdev_resources` instance to bind common CSID code to the right hardware behavior.

## Risks

- Any field layout change in `struct csid_device` affects common code and all hardware-specific implementations.
- Pad constants and RDI mapping must stay aligned: source pad index minus one is treated as the RDI/VC index.
- `struct csid_hw_ops` callbacks are optional only where common code checks for them; missing required callbacks would crash or fail at runtime.

## Test/Build Signals

- Build validates all extern operation-table declarations and shared helper prototypes against their implementations.
- Runtime validation comes from registering CSID subdevs, resolving selected hardware ops, and correctly configuring formats, links, reset, and streaming across supported SoC variants.
