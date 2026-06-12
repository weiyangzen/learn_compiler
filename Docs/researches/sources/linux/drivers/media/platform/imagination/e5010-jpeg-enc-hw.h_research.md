# Research: sources/linux/drivers/media/platform/imagination/e5010-jpeg-enc-hw.h

## Purpose
This header declares the E5010 hardware helper API and includes the core/MMU register maps needed by those helpers.

## Important APIs/Data Structures
It declares setters and helpers for interrupt enables, clock gating, CRC, memory input source, luma/chroma/output addresses, output size, image dimensions, luma/chroma strides, input subsampling, chroma order, quantization values, reset, output maximum size, interrupt clearing, encode start, MMU bypass, and IRQ status checks. There are no structs or enums defined here.

## Control Flow
There is no direct control flow. The declarations define the call sequence used by the V4L2 layer: initialize hardware, program per-frame addresses/dimensions/format/QP tables, start encode, detect/clear interrupts, and reset on failures.

## Dependencies
The header includes `e5010-core-regs.h` and `e5010-mmu-regs.h`, exposing register constants to users that need them. Function signatures use `void __iomem *`, `struct device *`, `u32`, and `bool`, so callers must be in kernel driver code with standard Linux types available.

## Integration Points
`e5010-jpeg-enc.c` includes this header and calls nearly every function from probe/init, device-run, IRQ, and PM paths. `e5010-jpeg-enc-hw.c` implements the declared functions.

## Risks
This is a narrow but hardware-sensitive API. The header does not document which functions can sleep, spin, or require the core to be idle; callers infer that from implementation. Direct inclusion of register headers means higher layers can still bypass wrappers for constants such as QP table offsets.

## Test/Build Signals
Compile success validates prototype agreement between the hardware implementation and V4L2 driver. Runtime signals include correct per-job hardware setup and IRQ completion when these helpers are called in the expected order.
