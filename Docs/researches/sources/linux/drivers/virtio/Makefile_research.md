# Research: sources/linux/drivers/virtio/Makefile

## Purpose

`drivers/virtio/Makefile` maps virtio Kconfig symbols to compiled objects. It is the build integration layer for the virtio core, transports, device drivers, debug support, dma-buf support, and RTC subcomponents.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIRTIO)` builds `virtio.o` and `virtio_ring.o`.
- `obj-$(CONFIG_VIRTIO_ANCHOR)` builds `virtio_anchor.o`.
- `obj-$(CONFIG_VIRTIO_BALLOON)`, `obj-$(CONFIG_VIRTIO_INPUT)`, `obj-$(CONFIG_VIRTIO_DMA_SHARED_BUFFER)`, and `obj-$(CONFIG_VIRTIO_DEBUG)` control files in this work item.
- Composite objects include `virtio_pci-y` and `virtio_rtc-y`, with feature-specific additions controlled by suboptions.

## Control Flow

Kbuild evaluates `obj-$(CONFIG_...)` expressions and includes objects as built-in, module, or absent depending on the symbol value. Composite variables such as `virtio_pci-y` and `virtio_rtc-y` assemble multiple source files into one logical module object.

## Dependencies

This file depends on symbol values defined by `drivers/virtio/Kconfig` and broader kernel configuration. It assumes the corresponding `.c` files exist and expose module or built-in initialization compatible with their selected build mode.

## Integration Points

- Connects `virtio.c`, `virtio_anchor.c`, `virtio_balloon.c`, `virtio_debug.c`, `virtio_dma_buf.c`, and `virtio_input.c` to the kernel build.
- Pulls in additional virtio files outside this work item when their symbols are enabled.
- Coordinates composite transport and RTC module composition.

## Risks

- Incorrect object mapping can silently omit a driver despite a selected Kconfig symbol or build a file without its required dependencies.
- Composite-object ordering matters when multiple source files contribute init or shared symbols.
- `virtio.o` and `virtio_ring.o` are paired under `CONFIG_VIRTIO`; selecting only one would break the virtio core.

## Test/Build Signals

Build signals are visible in `make drivers/virtio/` or full kernel builds under different configurations. The expected outputs are object/module generation for enabled symbols and no references to disabled source files. Link-time symbol resolution verifies that exported APIs and dependent objects are included together.
