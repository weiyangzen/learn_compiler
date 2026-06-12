# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_compat_css20.h

## Purpose
This header defines the AtomISP-facing CSS 2.x compatibility contract. It exposes stream/CSS environment structures, small buffer wrappers, event wrappers, constants for CSS buffering behavior, and selected CSS configuration/debug function prototypes.

## Important APIs/Data Structures
`enum atomisp_css_stream_state` tracks CSS stream lifecycle as uninitialized, created, started, or stopped. `struct atomisp_css_isys_config_info` describes input format and dimensions for external-ISP or multi-stream virtual-channel use. `struct atomisp_stream_env` is the main per-stream container: it stores CSS stream/config/info objects, pipe pointers/configs/extra configs, update flags, ACC stream state, virtual channel ID, and ISYS stream descriptors.

`struct atomisp_css_env` wraps `struct ia_css_env` and firmware bytes. `struct atomisp_s3a_buf`, `struct atomisp_dis_buf`, and `struct atomisp_css_buffer` wrap CSS statistics and buffer objects with AtomISP list ownership. `struct atomisp_css_event` combines CSS pipe identity with a CSS event.

The header declares CSS parameter setters for MACC, ECD, YNR, FC, AA, BAA, ANR, XNR, CNR, CTC, color conversion, DVS, ISP config IDs, firmware loading, debug dump helpers, and DVS-grid selection.

## Control Flow
The header itself has no executable control flow, but its structures define the state machine used by `atomisp_compat_css20.c`: initialize defaults, configure stream and pipe fields, create CSS pipes, create CSS streams, start, queue buffers, handle events, stop, and destroy. State transitions are represented with `enum atomisp_css_stream_state` and the presence or absence of pipe/stream pointers in `struct atomisp_stream_env`.

## Dependencies
It depends on V4L2 media-bus types and Intel CSS headers: `ia_css.h`, `ia_css_types.h`, `ia_css_acc_types.h`, and `sh_css_legacy.h`. It forward-declares AtomISP device and subdevice types to avoid a direct dependency cycle.

## Integration Points
`atomisp_internal.h` embeds `struct atomisp_css_env` in `struct atomisp_device`. `atomisp_subdev` state embeds `struct atomisp_stream_env` arrays, and `atomisp_fops.c`, `atomisp_ioctl.c`, and command-layer code use the buffer/statistic/event structures and declared APIs.

## Risks
This header is a shared ABI inside the driver. Changing array sizes, stream counts, CSS state semantics, or the layout of wrapper structures can break multiple users. `MAX_STREAMS_PER_CHANNEL` and CSS constants are hard-coded assumptions that must match firmware capabilities. Several declared functions accept raw pointers to CSS parameter structs, so caller ownership and lifetime must remain consistent.

## Test/Build Signals
The primary build signal is that all AtomISP PCI sources compile with the CSS headers in scope. Runtime signals are indirect: successful firmware loading, stream creation, and statistics/event handling validate that the structures match the implementation and firmware expectations.
