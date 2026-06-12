# Research: sources/linux/drivers/misc/bcm-vk/bcm_vk_dev.c

## Purpose
Implements the Broadcom VK PCI device lifecycle, firmware image loading, notification handling, reset path, miscdevice ioctls, mmap, panic reset, and shutdown behavior.

## Important APIs/Data Structures
Local image tables map SoC/revision to boot1/boot2 firmware names. Module parameters control `auto_load`, scratch DMA pages, and in-band SGL block count. Public cross-file functions include `bcm_vk_notf_irqhandler()`, `bcm_vk_handle_notf()`, `bcm_vk_blk_drv_access()`, `bcm_vk_auto_load_all_images()`, and `bcm_vk_release_data()`. File operations wire external message read/write/poll/open/release with local `bcm_vk_mmap()` and `bcm_vk_ioctl()`.

## Control Flow
Probe allocates `struct bcm_vk`, enables PCI, requests regions, sets 64-bit DMA mask, allocates scratch DMA, allocates MSI/MSI-X vectors, maps BARs, requests message/notification/tty IRQs, registers `/dev/bcm-vk.N`, creates a workqueue, initializes message queues, syncs card info, registers panic notifier, initializes tty and heartbeat, then optionally schedules autoload if boot ROM is ready. Firmware loading waits for SRAM/DDR windows, requests firmware in chunks, pushes boot1 through BAR1 or boot2 through DMA, signals codepush registers, waits for boot readiness, validates interface version, syncs message queues, and reads card metadata. Workqueue processing handles notifications, autoload, and inbound message draining. Reset drains messages, blocks driver access, signals shutdown/reset doorbells, clears state, waits for deinit, and reports special reset modes. Remove deinitializes heartbeat, resets the card, unregisters panic, tears down message/tty/misc/IRQ/BAR/PCI/DMA resources, and drops the kref.

## Dependencies
Depends on PCI/MSI-X, DMA coherent memory, firmware loading, miscdevice, workqueues, panic notifier, kref, IDA, UAPI VK ioctls, and other VK objects for message queues, scatter-gather, heartbeat, and tty support.

## Integration Points
Userspace uses `/dev/bcm-vk.N` for message I/O plus `VK_IOCTL_LOAD_IMAGE`, `VK_IOCTL_RESET`, and BAR2 mmap. Firmware files are loaded from the kernel firmware search path. IRQs integrate with message queue handlers from `bcm_vk_msg.o` and optional tty handlers. Panic and shutdown paths notify or reset the card.

## Risks
The probe path has many staged resources and must preserve cleanup order. Firmware loading is timing-sensitive and depends on exact boot status bits. Reset kills user processes using VK contexts except the reset initiator. BAR access assumes the PCIe interface is alive; notification handling blocks driver access when reads return all ones. The PCI id table includes Valkyrie while image logic also knows Viper, so matching support should be reviewed when adding devices.

## Test/Build Signals
Build should cover tty-enabled/disabled and firmware loader APIs. Runtime validation should include probe/remove error injection, MSI allocation with minimum and maximum vectors, autoload success/failure, manual load ioctl ordering, reset ioctl during active users, BAR2 mmap bounds, notification/peer log handling, panic notifier behavior, and clean shutdown state updates.
