# Research: sources/linux/drivers/iio/buffer/Makefile

## Purpose
This Makefile maps IIO buffer Kconfig symbols to the object files implementing each generic buffer helper.

## Important APIs/data structures
The object mappings are `industrialio-buffer-cb.o`, `industrialio-buffer-dma.o`, `industrialio-buffer-dmaengine.o`, `industrialio-hw-consumer.o`, `industrialio-triggered-buffer.o`, and `kfifo_buf.o`.

## Control flow
There is no runtime control flow. Kbuild includes each object when the corresponding `CONFIG_IIO_*` symbol is enabled.

## Dependencies
The file depends on Kbuild's `obj-$(CONFIG_...)` convention and on the Kconfig symbols in the same directory.

## Integration points
It connects IIO buffer helper selections to compiled code used by sensor drivers and in-kernel consumers.

## Risks
If Kconfig and Makefile entries diverge, selected helpers may not build or stale objects may be compiled unexpectedly. The comment requests alphabetical ordering, which helps avoid merge conflicts and omissions.

## Test/build signals
Build with each buffer config as built-in and module to confirm the expected object is compiled and linked. `IIO_BUFFER_DMAENGINE` should bring in both its object and the generic DMA buffer object through Kconfig selection.
