# Research: sources/linux/drivers/misc/bcm-vk/bcm_vk.h

## Purpose
Defines Broadcom VK shared register constants, device state, inline MMIO helpers, alert metadata, and cross-file function prototypes.

## Important APIs/Data Structures
Register macros describe BAR0 boot/status/error/doorbell registers and BAR1/BAR2 message, DMA, version, DAUTH, scratch, peer log, and monitoring layouts. `struct bcm_vk` is the central per-card state, containing PCI device, BAR mappings, miscdevice, kref, message queues, workqueue, DMA scratch area, panic notifier, heartbeat, alerts, optional tty state, and card info. Inline helpers `vkread32`, `vkwrite32`, `vkread8`, and `vkwrite8` wrap MMIO. `bcm_vk_msgq_marker_valid()` checks firmware queue readiness.

## Control Flow
The header itself has no standalone runtime flow, but its inline helpers are used throughout the driver for register access and readiness checks. Optional tty functions become no-op stubs when `CONFIG_BCM_VK_TTY` is disabled.

## Dependencies
Depends on PCI, miscdevice, kref, IRQ, poll, TTY, user access, firmware, UAPI `bcm_vk.h`, and internal `bcm_vk_msg.h`.

## Integration Points
Included by VK device, message, scatter-gather, heartbeat, and tty sources. It exposes prototypes for file operations, IRQ handlers, message queue sync, reset notification, auto image loading, heartbeat, and alert handling.

## Risks
Register offsets and bit definitions are firmware ABI. `struct bcm_vk` is broad shared state, so lock ownership matters across files. Optional tty stubs can hide missing behavior in TTY-disabled builds. BAR numbering assumes 64-bit BAR spacing in callers.

## Test/Build Signals
Compile both tty-enabled and disabled builds. Runtime validation should confirm BAR register reads, message queue marker detection, alert bit extraction, and that firmware ABI changes are reflected consistently in all users of these constants.
