# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys.c

## Purpose
This file is the IPU6 input-system auxiliary driver. It registers the media/V4L2 graph, CSI-2 receiver subdevices, capture video nodes, async sensor notifier, runtime power hooks, firmware message buffer pool, iWake watermark programming, and ISYS interrupt handling.

## Important APIs/Data Structures
Key exported routines are `update_watermark_setting()`, `ipu6_get_fw_msg_buf()`, `ipu6_put_fw_msg_buf()`, and `ipu6_cleanup_fw_msg_bufs()`. Important internal structures include `struct ltr_did`, `struct isys_fw_msgs`, `struct sensor_async_sd`, and `struct ipu6_isys`. The auxiliary driver uses `ipu6_isys_auxdrv_data` to expose `isys_isr()` to the IPU6 bus layer.

## Control Flow
`isys_probe()` allocates ISYS state, initializes stream objects, maps firmware/package data for non-secure mode, allocates firmware message buffers, selects the PHY power callback by hardware version, and registers media devices. Registration creates media and V4L2 devices, video nodes, CSI-2 subdevices, CSI-to-video links, and async fwnode sensor matches. Runtime resume initializes MMU hardware, TSC sync, ISYS IRQ registers, and LTR/DID state. Interrupt handling drains CSI status and firmware response queues, completing stream command completions, returning firmware message buffers, dispatching buffer-ready events, and generating SOF/EOF notifications.

## Dependencies
This file depends on the auxiliary bus, IPU6 bus and DMA helpers, CPD firmware helpers, buttress PM/TSC helpers, IPU bridge ACPI/fwnode parsing, V4L2 async/media APIs, CSI-2 register constants, platform register constants, and MMU hardware init/cleanup.

## Integration Points
The PCI driver creates the ISYS auxiliary device and passes platform data. The video layer consumes firmware message buffers and stream state. CSI-2 helpers provide subdevice initialization, error accounting, and SOF/EOF events. Runtime PM coordinates MMU readiness and power state used by the ISR.

## Risks
Probe and remove ordering is delicate: notifier cleanup, video cleanup, CSI cleanup, firmware mapping, PM QoS, and stream mutex destruction must stay paired. ISR code must not process interrupts while power is off. Firmware message buffers move between two lists under a spinlock, and stale firmware context can force an ISYS reset requirement.

## Test/Build Signals
Build signals include auxiliary driver registration and namespace imports for IPU6 and IPU bridge. Runtime signals include media device registration, sensor async binding, successful runtime resume/suspend, firmware response completions, no empty firmware message pool failures, and correct handling of stream-open suspend refusal.
