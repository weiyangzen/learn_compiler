# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-cec.h

## Purpose
`vivid-cec.h` declares the CEC integration points exported by vivid's CEC emulation implementation.

## Important APIs/Data Structures
The header declares `vivid_cec_alloc_adap()` for allocating a CEC adapter tied to a vivid device, index, and source/sink role. It also declares `vivid_cec_bus_thread()`, the kthread function that emulates CEC bus arbitration and delivery.

## Control Flow
Core vivid instance creation calls `vivid_cec_alloc_adap()` for HDMI-capable capture and output endpoints, then starts `vivid_cec_bus_thread()` when at least one CEC adapter exists. The thread receives the `struct vivid_dev` pointer as its argument.

## Dependencies
The header relies on declarations for `struct cec_adapter` and `struct vivid_dev` supplied by includers such as `vivid-core.h`.

## Integration Points
`vivid-core.c` includes this header for adapter allocation and kthread startup. `vivid-cec.c` provides the implementations.

## Risks
This header does not provide disabled stubs, so callers must use appropriate configuration guards or rely on build object selection matching references. Signature changes must be synchronized with both core and CEC implementation.

## Test/Build Signals
Build validation is successful vivid compilation with `CONFIG_VIDEO_VIVID_CEC=y`. Runtime behavior is validated through adapter registration and CEC thread operation in HDMI-enabled vivid instances.
