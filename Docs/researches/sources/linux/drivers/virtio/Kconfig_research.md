# Research: sources/linux/drivers/virtio/Kconfig

## Purpose

`drivers/virtio/Kconfig` declares the configuration menu and dependency graph for virtio core support and selected virtio transport/device drivers. It determines which objects in the virtio directory can be built and which infrastructure options they require.

## Important APIs/Data Structures

- `CONFIG_VIRTIO` is a tristate selected by virtio bus implementations and selects `VIRTIO_ANCHOR`.
- `CONFIG_VIRTIO_MENU` exposes the user-visible "Virtio drivers" menu.
- Transport and library options include `VIRTIO_PCI`, `VIRTIO_PCI_LIB`, `VIRTIO_PCI_LIB_LEGACY`, `VIRTIO_PCI_LEGACY`, `VIRTIO_VDPA`, and `VIRTIO_MMIO`.
- Device options in this subset include `VIRTIO_BALLOON`, `VIRTIO_INPUT`, `VIRTIO_DMA_SHARED_BUFFER`, and `VIRTIO_DEBUG`.
- Newer options include `VIRTIO_MEM` and `VIRTIO_RTC` with suboptions for PTP, Arm cross timestamping, and RTC class support.

## Control Flow

Kconfig has declarative control flow. `VIRTIO_MENU` gates visible virtio options. Individual symbols express dependencies and selects, which the build system later maps to object inclusion through the Makefile. Some symbols are hidden helpers selected by visible options, while others are tristate modules.

## Dependencies

Dependencies include kernel subsystems such as PCI, VDPA, LIBNVDIMM, BALLOON, PAGE_REPORTING, MEMORY_HOTPLUG/HOTREMOVE, INPUT, HAS_IOMEM, HAS_DMA, DMA_SHARED_BUFFER, PTP_1588_CLOCK, RTC_CLASS, and architecture constraints for virtio-mem and PCI legacy administration.

## Integration Points

- Drives `sources/linux/drivers/virtio/Makefile` object selection.
- Controls whether `virtio.c`, `virtio_balloon.c`, `virtio_input.c`, `virtio_dma_buf.c`, and `virtio_debug.c` participate in builds.
- Provides help text for kernel configuration users and module naming expectations.

## Risks

- Missing dependencies can expose build failures in configurations where subsystem APIs are absent.
- Hidden selects such as `VIRTIO_ANCHOR`, `BALLOON`, or `PAGE_REPORTING` are part of the compile-time contract for corresponding source files.
- `VIRTIO_HARDEN_NOTIFICATION` depends on `BROKEN`, signaling known unresolved driver issues if forced on.
- Disabling legacy PCI support changes device compatibility even if the modern driver still builds.

## Test/Build Signals

Useful signals are allmodconfig/allnoconfig-style builds, targeted builds with `VIRTIO_BALLOON=m`, `VIRTIO_INPUT=m`, `VIRTIO_DMA_SHARED_BUFFER=m`, and `VIRTIO_DEBUG=y`, plus dependency checks that unavailable subsystems hide or reject unsupported options.
