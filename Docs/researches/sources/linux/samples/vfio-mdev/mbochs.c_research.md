# Research: sources/linux/samples/vfio-mdev/mbochs.c

## Purpose
Implement a VFIO mediated virtual PCI display device that emulates enough Bochs/QEMU stdvga behavior for display drivers.

## Important APIs/Data Structures
Core state is `struct mdev_state`, containing a `vfio_device`, virtual PCI config space, BAR masks, VBE registers, backing pages, EDID region, and exported dmabufs. `struct mbochs_type` defines small/medium/large mdev types. `struct mbochs_mode` describes active framebuffer layout, and `struct mbochs_dmabuf` tracks exported display planes.

## Control Flow
Module init registers a character device, mdev driver, class, parent device, and mdev parent types. Probe allocates a VFIO device and registers it. VFIO init reserves memory budget, allocates config/page arrays, initializes EDID and VBE state, and creates PCI config space. Read/write route accesses across config, MMIO, EDID, and framebuffer memory. IOCTLs report VFIO device/region/IRQ info, reset VBE state, query graphics planes, and export dmabufs. Close unlinks dmabufs and releases backing pages; module exit unregisters parent, devices, driver, cdev, and class.

## Dependencies
Depends on VFIO, mdev, emulated IOMMU VFIO helpers, PCI constants, DMA-BUF, DRM fourcc/plane definitions, and kernel page mapping APIs.

## Integration Points
Integrates mediated device sysfs types, VFIO PCI-like regions, mmap fault handling, EDID graphics region capability, VBE MMIO emulation, and dma-buf export for display scanout.

## Risks
It is sample emulation with limited register coverage and no IRQs. Memory accounting is coarse by mdev type, and framebuffer validity depends on guest-programmed VBE registers. The module parameter is named `count` while its description refers to memory.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_VFIO_MDEV_MBOCHS`; runtime signals are mdev type availability, successful VFIO opens, valid region info, and dmabuf export after a guest configures a framebuffer.
