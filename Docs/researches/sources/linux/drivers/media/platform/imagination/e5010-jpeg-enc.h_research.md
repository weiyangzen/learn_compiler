# Research: sources/linux/drivers/media/platform/imagination/e5010-jpeg-enc.h

## Purpose
This header defines constants, state structures, format descriptors, and helper conversion for the E5010 JPEG encoder driver.

## Important APIs/Data Structures
Constants cover plane count, JPEG header size, min/max/default dimensions, module name, marker values, Huffman/quantization marker lengths, component counts, sampling factors, and QP table sizing. `struct e5010_q_data` stores per-queue format, dimensions, adjusted dimensions, plane sizes/strides, sequence, and crop. `struct e5010_dev` stores global V4L2/mem2mem/video-device state, MMIO bases, clock, last context, mutex, and hardware spinlock. `struct e5010_context` stores per-file V4L2 state, output/capture queues, quality, QP tables, and controls. `struct e5010_fmt` describes supported V4L2 formats. `to_e5010_context()` maps a file to its context.

## Control Flow
The header does not execute runtime logic. Its structures are populated during probe/open/default-format setup, updated by ioctls and controls, consumed during queue setup and `device_run`, and read during IRQ completion/header writing.

## Dependencies
It includes V4L2 controls, device, and file-handle headers. The source file also relies on this header's constants for JPEG header construction, crop constraints, QP table generation, and capture buffer sizing.

## Integration Points
`e5010-jpeg-enc.c` is the primary consumer and uses every structure here. `e5010-jpeg-enc-hw.c` stays independent of these V4L2-facing structures, preserving separation between hardware register helpers and driver policy.

## Risks
`HEADER_SIZE` is a fixed allocation assumption for generated headers. `MAX_PLANES` is two, matching current semiplanar formats; adding formats with different plane counts would require structure and queue logic changes. `struct e5010_dev.last_context_run` is used to avoid unnecessary QP reloads, so context lifecycle and hardware serialization must keep it valid.

## Test/Build Signals
Compile success verifies structure field use across the driver. Runtime validation includes correct queue defaults, control setup, format negotiation, crop persistence, sequence numbering, QP table updates, and safe context teardown.
