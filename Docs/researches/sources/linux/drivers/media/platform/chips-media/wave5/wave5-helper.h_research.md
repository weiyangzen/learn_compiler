# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-helper.h

## Purpose
`wave5-helper.h` declares the shared helper API used by Wave5 decoder and encoder code.

## Important APIs/data structures
It defines `FMT_TYPES` as 2 and `MAX_FMTS` as 12, matching the two format categories used by the driver: codec and raw formats. It declares helper functions for state names, instance cleanup/release, vb2 queue initialization, event subscription, output format retrieval, VPU format lookup, V4L2 fourcc to Wave standard mapping, queued buffer return, pixel-format update, and IRQ FIFO allocation.

## Control flow
This header does not implement control flow, but it shapes common front-end flow: open paths allocate FIFOs and queues, ioctl paths use format lookup/update helpers, streamoff paths return buffers, and release paths pass a codec-specific close function into the common release helper.

## Dependencies
The header includes `wave5-vpu.h`, so its declarations depend on central Wave5 types such as `struct vpu_instance`, `struct vpu_device`, `struct vpu_format`, and enum definitions for instance state/type and standards. It also references V4L2 and vb2 types through those included definitions.

## Integration points
Both `wave5-vpu-dec.c` and the corresponding encoder path include this header. It is the narrow shared API between codec front ends and common support code in `wave5-helper.c`.

## Risks
The fixed `MAX_FMTS` value must stay large enough for each format table. Since helpers accept arrays sized as `fmt_list[MAX_FMTS]`, table and constant drift can hide missing formats or prematurely reject valid indexes. Declarations here must remain synchronized with `wave5-helper.c`.

## Test/build signals
Compile failures in decoder or encoder files are the main signal for stale declarations. Functional signals include successful format enumeration across all entries up to `MAX_FMTS` and stable open/release behavior through the declared helpers.
