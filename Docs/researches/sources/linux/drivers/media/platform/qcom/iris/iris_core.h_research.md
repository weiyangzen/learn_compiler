# Research: sources/linux/drivers/media/platform/qcom/iris/iris_core.h

## Purpose
`iris_core.h` defines the top-level device state container for the Iris driver and declares core lifecycle functions. It is the central contract tying platform resources, V4L2 devices, shared HFI queues, firmware ops, power state, and active instances together.

## Important APIs/data structures
`struct iris_core` contains device pointers, MMIO base, IRQ, decoder/encoder video devices, V4L2 ops, vb2 ops, interconnects, power domains, clocks, resets, platform data, core state, command/message/debug queues, response packet storage, HFI command and response ops, init completion, delayed system error work, instance list, and decoder/encoder firmware capability arrays. It also defines `enum domain_type`, `struct icc_info`, `IRIS_FW_VERSION_LENGTH`, and `IFACEQ_CORE_PKT_SIZE`.

## Control flow
The header is declarative, but the object layout reflects lifecycle flow: platform/probe fills resources, core init allocates queues and starts firmware, HFI response handlers use packet state and completions, instances are linked into `instances`, and core deinit releases queues/firmware/power.

## Dependencies
It includes Linux types, PM domain support, V4L2 device definitions, HFI common/queue declarations, platform data, resource and state headers.

## Integration points
Almost every Iris component receives a `struct iris_core *`: firmware loading, VPU power, HFI queue operations, command/response dispatch, controls capability initialization, and instance lookup all depend on this structure.

## Risks
This structure is a shared concurrency boundary. Changes to locking, response buffers, queue pointers, or HFI ops affect interrupt handlers and session threads. Capability arrays are separated for encoder and decoder because IDs overlap; collapsing them would corrupt control defaults.

## Test/build signals
Build coverage catches field/prototype changes across the driver. Runtime signals include correct probe, open/close, suspend/resume, system-error recovery, and independent decoder/encoder capability initialization.
