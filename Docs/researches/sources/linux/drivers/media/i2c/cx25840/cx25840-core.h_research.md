# Research: sources/linux/drivers/media/i2c/cx25840/cx25840-core.h

## Purpose
This header defines the internal contract shared by the CX25840 driver component files. It centralizes the device model enum, private state layout, model helper predicates, and cross-file function declarations.

## Important APIs and Data Structures
`enum cx25840_model` lists supported AV core variants: CX23885/787/888, CX2310X, CX25840/841/842/843, and CX25836/837. `enum cx25840_media_pads` defines the optional media-controller input and video-output pads.

`struct cx25840_state` is the main private state. It stores the I2C client, V4L2 subdev, control handler, audio controls, workaround flags, generic mode, radio state, current standard, video/audio input selections, audio clock, tuner audio mode, VBI offsets, model and revision IDs, firmware initialization state, async firmware work/wait objects, IR state, and optional media pads. Helper functions convert from `v4l2_subdev` or `v4l2_ctrl` to state and classify chip families.

## Control Flow
The header has no runtime control flow, but it defines how control flows across files. Core code calls firmware, audio, VBI, and IR functions through declarations here; sibling files call back into low-level register helpers and model predicates from this header.

## Dependencies
It includes Linux V4L2, V4L2 device/control, and I2C headers. It also relies on public CX25840 interface types such as `enum cx25840_video_input` and `enum cx25840_audio_input` being visible to compilation units that include the corresponding public driver interface before or alongside this header.

## Integration Points
This header is included by `cx25840-core.c`, `cx25840-audio.c`, `cx25840-firmware.c`, `cx25840-ir.c`, and `cx25840-vbi.c`. It is the binding point that lets the composite module share state and low-level register access while keeping audio, firmware, IR, and VBI code in separate files.

## Risks
Changing `struct cx25840_state` affects all component files and any assumptions about initialized fields in probe, reset, or remove paths. The model helper predicates gate many hardware-specific register sequences, so incorrect model classification can program invalid registers. Cross-file declarations must match definitions exactly or the composite module will fail to build.

## Test and Build Signals
Build signal is successful compilation of all CX25840 component files with consistent prototypes. Runtime signals include correct model-specific branches in core, audio, VBI, and IR code, and stable state transitions for standard selection, routing, firmware initialization, and removal.
