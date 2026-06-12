# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys.c

## Purpose
This file is the IPU7 ISYS auxiliary driver. It probes and removes the input system, registers the media/V4L2 graph, discovers external camera sensors through async fwnode endpoints, allocates firmware message buffers, manages runtime PM and hardware IRQ setup, and dispatches firmware and CSI2 interrupt responses.

## Important APIs/Data Structures
- `isys_probe()` allocates `struct ipu7_isys`, initializes MMU/firmware/media devices, streams, QoS, and message buffers.
- `isys_register_devices()` registers the media device, V4L2 device, capture video nodes, CSI2 subdevices, media links, and async notifier.
- `isys_notifier_init()` parses CSI2 DPHY/CPHY endpoints and stores per-sensor port/lane configuration in `struct sensor_async_sd`.
- `ipu7_get_fw_msg_buf()`, `ipu7_put_fw_msg_buf()`, and `ipu7_cleanup_fw_msg_bufs()` manage reusable DMA-backed firmware message buffers.
- `ipu7_isys_setup_hw()` enables ISYS firmware and CSI legacy IRQs.
- `isys_isr_one()` handles one firmware response token.
- `isys_isr()` services power-gated ISYS IRQ status for firmware and CSI2 legacy sources.

## Control Flow
Probe defers until the parent IPU bus is ready, resumes runtime PM, allocates the ISYS object and CSI2 array, initializes MMU hardware long enough for firmware/device registration, allocates firmware message buffers, initializes firmware, registers media graph objects, initializes logging, cleans MMU hardware, and drops runtime PM. Runtime resume reinitializes MMU hardware, sets latency QoS, starts TSC sync, and marks ISYS powered; runtime suspend disables IRQs, clears power state, restores QoS, and marks MMU not ready. ISR handling checks power, reads CSI and firmware IRQ status, clears sources, dispatches per-port CSI2 ISR work, drains firmware responses through `isys_isr_one()`, and repeats while relevant status remains.

## Dependencies
The file depends on the auxiliary bus, PCI/media/V4L2 async frameworks, IPU bridge sensor helpers, IPU7 bus, firmware ISYS, DMA, MMU, CPD, CSI PHY/CSI2, video, and platform register definitions. It also imports the `INTEL_IPU7` and `INTEL_IPU_BRIDGE` namespaces.

## Integration Points
This is the owner of the `struct ipu7_isys` object consumed by CSI2, video, queue, and firmware code. It creates all media links from sensors to CSI2 and CSI2 to capture nodes. Firmware command paths in video/queue use its message buffer pools. Firmware responses complete stream-control completions and call queue-ready or CSI SOF/EOF helpers.

## Risks
The driver has many staged init and cleanup paths; missing a cleanup step can leave registered media nodes, DMA buffers, or QoS requests. ISR code holds `power_lock` while draining firmware/CSI status, so handlers must avoid long blocking operations. Message buffers are moved between free and firmware lists by container arithmetic over a union member; wrong pointer values passed to `ipu7_put_fw_msg_buf()` would corrupt lists. Suspend refuses if a stream is open, making `stream_opened` accounting critical.

## Test/Build Signals
Build should validate auxiliary driver registration, module imports, and media/V4L2 APIs. Runtime signals include successful probe, visible media graph and video nodes, async sensor binding with immutable sensor-to-CSI links, runtime PM resume/suspend without MMU errors, firmware response handling without unknown stream ids, and no interrupt storms after stream stop/remove.
