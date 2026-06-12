# Research: sources/linux/include/linux/initrd.h

## Purpose
Declares initrd/initramfs address, size, reservation, release, and console helpers.

## Important APIs/Data Structures
Exports legacy `rd_image_start`, `rd_prompt`, `rd_doload`, `rd_size`, `initrd_start`, `initrd_end`, physical initrd values, initramfs linker symbols, `reserve_initrd_mem()`, `wait_for_initramfs()`, `free_initrd_mem()`, and `console_on_rootfs()` with stubs when initrd support is absent.

Representative prototypes/inlines: `extern void free_initrd_mem(unsigned long, unsigned long);`; `extern void __init reserve_initrd_mem(void);`; `extern void wait_for_initramfs(void);`; `void console_on_rootfs(void);`.

## Control Flow
Boot code records physical initrd placement, reserves memory, unpacks or waits for initramfs, then frees initrd memory when no longer needed.

## Dependencies
- Configuration gates observed: `CONFIG_BLK_DEV_INITRD`.

## Integration Points
Used by architecture boot setup, memory reservation, rootfs initialization, and early console setup.

## Risks
Address/size values cross physical and virtual address domains. Configuration stubs mean callers must not assume an initrd exists.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
