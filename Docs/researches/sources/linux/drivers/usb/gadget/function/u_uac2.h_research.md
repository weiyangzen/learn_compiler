# Research: sources/linux/drivers/usb/gadget/function/u_uac2.h

## Purpose
This header defines defaults and option state for the USB Audio Class 2 gadget function.

## Important APIs and Data Structures
Default macros define playback/capture channel masks, sample rates, sample sizes, high-speed bInterval values, capture sync type, mute/volume ranges, request counts, and default terminal types. `struct f_uac2_opts` embeds a USB function instance and stores playback/capture format parameters, capture sync and interval fields, feature-unit mute/volume options, request count, feedback drift limit, bound flag, descriptor string names, playback/capture terminal types, mutex, and refcount.

## Control Flow
The UAC2 function allocates options, applies defaults or configfs-provided values, and at bind time maps them into UAC2 descriptors and a `struct g_audio` configuration. Streaming and ALSA interaction are delegated to `u_audio.c`, including feedback behavior governed by `fb_max`.

## Dependencies
The header depends on USB composite declarations and `uac_common.h` for configurable sample-rate array length.

## Integration Points
`f_uac2.c` consumes this state for descriptor construction, configfs attributes, and shared audio runtime setup. String fields customize function, control interface, clock source, terminal, channel, and feature-unit names.

## Risks
UAC2 feedback bandwidth depends on `fb_max`, endpoint intervals, and sync mode; inconsistent values can prevent valid descriptor or bandwidth selection. Volume resolution/range and rate arrays must be coherent. Refcount/bound locking must prevent active descriptor changes.

## Test and Build Signals
Build signal is UAC2 function compilation. Runtime validation includes configfs defaults, host UAC2 enumeration, ALSA PCM creation, playback/capture at advertised rates, feedback endpoint behavior for async capture, and mute/volume control synchronization.
