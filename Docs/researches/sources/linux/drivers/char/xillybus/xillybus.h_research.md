# Research: sources/linux/drivers/char/xillybus/xillybus.h

## Purpose
Defines the shared runtime data structures for the PCIe/Open Firmware Xillybus stack: DMA buffers, discovered channels, endpoint-wide state, and exported entry points used by transport frontends.

## Important APIs/Data Structures
- `struct xilly_buffer`: DMA-mapped host buffer descriptor.
- `struct xilly_channel`: rich per-stream state for FPGA-to-host and host-to-FPGA directions, including buffer rings, locks, wait queues, EOF/hangup flags, and policy bits.
- `struct xilly_endpoint`: transport-independent device-wide state containing registers, channels, message buffer DMA, and endpoint wait state.
- `struct xilly_idt_handle` and `struct xilly_mapping`: discovery and DMA bookkeeping helpers.
- Exported APIs `xillybus_isr()`, `xillybus_init_endpoint()`, `xillybus_endpoint_discovery()`, and `xillybus_endpoint_remove()`.

## Control Flow
The header has no active control flow, but it defines the state machine that runtime code mutates. The comments are especially important: they explain the “wr_ means FPGA writes / host reads” naming convention, which is fundamental to understanding the I/O logic in `xillybus_core.c`.

## Dependencies
- Linux list, device, DMA, interrupt, scheduling, cdev, spinlock, mutex, and workqueue facilities.
- Transport frontends and the core implementation that include this header.

## Integration Points
This file is the common contract between `xillybus_core.c` and transport-specific probes such as `xillybus_of.c` and `xillybus_pcie.c`. It is also the type definition source consumed by any code that handles discovered Xillybus channels.

## Risks
The structures encode intricate concurrency and buffer-ring semantics. Small field changes can break ISR logic, flush behavior, or open/read/write ordering. The naming convention is counterintuitive by design, so readers and maintainers are prone to directionality mistakes without the header comments.

## Test/Build Signals
Build signals are broad: every Xillybus translation unit depends on these type definitions compiling consistently. Runtime validation is indirect but critical, because correct buffer indexes, wait queues, and lock ownership all rely on this shared layout.
