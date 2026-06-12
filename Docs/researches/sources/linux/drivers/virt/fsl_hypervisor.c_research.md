# Research: sources/linux/drivers/virt/fsl_hypervisor.c

## Purpose
Implements the Freescale hypervisor management driver. It provides `/dev/fsl-hv` ioctls for partition management, memory copy, doorbells, and device-tree properties; per-open read/poll queues for incoming doorbells; shutdown handling; and notifier registration for failover/state-change events.

## Important APIs/Data Structures
Important file operations are `fsl_hv_ioctl()`, `fsl_hv_read()`, `fsl_hv_poll()`, `fsl_hv_open()`, and `fsl_hv_close()`. Ioctl helpers include `ioctl_restart()`, `ioctl_status()`, `ioctl_start()`, `ioctl_stop()`, `ioctl_memcpy()`, `ioctl_doorbell()`, and `ioctl_dtprop()`. Doorbell state uses `struct doorbell_queue`, `struct doorbell_isr`, `db_list`, and `isr_list`. Kernel clients use exported `fsl_hv_failover_register()` and `fsl_hv_failover_unregister()`.

## Control Flow
Init checks for `/hypervisor` with `fsl,hv-version`, registers the miscdevice, initializes doorbell lists, and registers IRQ handlers for `epapr,hv-receive-doorbell` nodes. Reads block until per-open doorbell queues receive handles from ISR paths. Ioctls copy typed parameters from userspace and invoke Freescale hypercalls. State-change doorbells queue data to userspace and wake a threaded IRQ to call the blocking notifier chain if the managed partition stopped.

## Dependencies
Depends on Freescale hypercall helpers in `asm/fsl_hcalls.h`, `linux/fsl_hypervisor.h` UAPI, OF device tree parsing, IRQ mapping/requesting, miscdevice, notifier chains, GUP for memcpy, and orderly poweroff.

## Integration Points
Userspace accesses `/dev/fsl-hv` for partition and doorbell control. Device tree describes receive doorbells and special shutdown/state-change behavior. Kernel drivers can subscribe to failover notifications through exported notifier helpers.

## Risks
`ioctl_memcpy()` pins user pages and constructs an aligned scatter/gather list; overflow, pin-count, and copy-direction checks are central. Doorbell queues are fixed at 16 entries and silently drop when full. Memory barriers coordinate ISR queue writes with lockless read-side assumptions. Init cleanup for out-of-memory frees registered IRQs but ordinary IRQ request failures skip individual nodes and continue.

## Test/Build Signals
Validation should cover no-hypervisor probe rejection, miscdevice registration, every ioctl command and copy fault path, GUP-backed memcpy with misaligned buffers, read/poll blocking and nonblocking behavior, doorbell IRQ delivery, shutdown doorbell poweroff, and failover notifier invocation.
