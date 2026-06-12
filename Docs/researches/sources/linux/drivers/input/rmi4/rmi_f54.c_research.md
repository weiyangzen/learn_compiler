# Research: sources/linux/drivers/input/rmi4/rmi_f54.c

## Purpose
Implements Synaptics RMI4 Function 54 diagnostics as a V4L2 touch/video capture source. It requests capacitance/image reports from the controller and exposes them through videobuf2 buffers.

## Important APIs/Data Structures
`enum rmi_f54_report_type` defines supported diagnostic reports. `struct f54_data` stores electrode counts, capabilities, current report type, report buffer, command state, workqueue/completion synchronization, and V4L2/vb2 objects. Important functions include `rmi_f54_request_report()`, `rmi_f54_work()`, V4L2 ioctl handlers, `rmi_f54_probe()`, and `rmi_f54_remove()`.

## Control Flow
Probe allocates data, reads F54 query properties, initializes locks and report buffer, creates a single-thread workqueue, maps valid report types to V4L2 inputs, configures the first input, registers a V4L2 device, initializes a vb2 queue, and registers a touch video node. Config clears F54 IRQ bits because polling/completion is used. When a buffer is queued, the driver writes the report type and GET_REPORT command, waits for the delayed work to observe command completion, reads report FIFO data in 32-byte chunks, copies data into the vb2 plane, and completes the buffer.

## Dependencies
Depends on RMI core I/O, V4L2 device/ioctl APIs, videobuf2 vmalloc memory ops, workqueues, mutexes, and completions. It can use electrode counts discovered by F55 through `rmi_driver_data.num_rx_electrodes` and `num_tx_electrodes`.

## Integration Points
The handler `rmi_f54_handler` binds function `0x54`. It presents diagnostic data to userspace as a V4L2 touch capture device with selectable inputs for supported report types. It shares electrode geometry with F55 when available.

## Risks
Report acquisition is serialized by mutexes and timeouts; a stuck command produces buffer errors. SMBus transfer limits drive 32-byte FIFO chunks. The source snapshot contains a duplicate declaration of `rmi_dev` in `rmi_f54_get_report_size()`, which is a build-risk signal. Buffer sizes assume maximum `tx * rx * sizeof(u16)` is sufficient for all selected report formats.

## Test/Build Signals
Build signals include V4L2/vb2 dependencies and `rmi_f54_handler`. Runtime tests should register a video node, enumerate inputs/formats, queue read/mmap buffers, verify report sizes and pixel formats for 8-bit and 16-bit reports, and exercise command timeout/error paths.
