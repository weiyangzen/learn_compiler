# Research: sources/linux/drivers/spi/spidev.c

## Purpose
This file implements the generic character-device userspace interface for selected SPI devices. It exposes `/dev/spidevB.C` nodes, allowing userspace to perform simple synchronous reads/writes, configure SPI mode parameters through ioctls, and submit segmented full-duplex SPI messages.

## Important APIs/data structures
The main private structure is `struct spidev_data`, which stores the character device number, `spi_lock`, backing `struct spi_device *`, global device-list entry, open-user count, TX/RX bounce buffers, and the current userspace-selected speed. Global state includes the fixed SPI char major `153`, a 32-bit minor bitmap, `device_list`, `device_list_lock`, the `spidev_class`, and the `bufsiz` module parameter.

Important file operations are `spidev_read()`, `spidev_write()`, `spidev_ioctl()`, optional `spidev_compat_ioctl()`, `spidev_open()`, and `spidev_release()`. SPI transfer helpers include `spidev_sync_unlocked()`, `spidev_sync_read()`, `spidev_sync_write()`, `spidev_get_ioc_message()`, and `spidev_message()`. Driver binding uses `spidev_spi_ids`, `spidev_dt_ids`, `spidev_acpi_ids`, `spidev_probe()`, and `spidev_remove()`.

## Control flow
Module init registers the fixed char major, registers the `spidev` class, then registers the SPI driver. Probe optionally runs match-data validation, allocates `spidev_data`, initializes locking and list state, allocates the first free minor, creates a class device named from controller bus and chip select, records the initial max speed, and stores driver data on the SPI device. Remove blocks new opens, sets `spidev->spi` to `NULL` under the per-device lock so existing descriptors can fail with `-ESHUTDOWN`, removes the list entry and device node, clears the minor bit, and frees state when no file descriptors remain.

Open finds the matching `spidev_data` by device number under `device_list_lock`, lazily allocates TX and RX bounce buffers sized by `bufsiz`, increments `users`, and stores the pointer in `filp->private_data`. Release decrements `users`, frees bounce buffers on last close, frees the whole object if the underlying SPI device was already removed, resets cached speed otherwise, and aborts target-mode transfers when enabled.

Read and write are single-transfer synchronous operations. They reject requests larger than `bufsiz`, take `spi_lock`, fail if the SPI device was removed, copy write data from userspace when needed, run `spi_sync()` through helper messages, and copy read data back to userspace. `SPI_IOC_MESSAGE(N)` ioctls are copied into kernel `struct spi_ioc_transfer` arrays, converted into `struct spi_transfer` entries using aligned slices of the bounce buffers, submitted as one `spi_message`, and any RX slices are copied back.

Mode ioctls read or write mode, LSB-first, bits-per-word, and max-speed settings. Write operations save the old SPI setting, apply the requested value after checking `SPI_MODE_MASK`, call `spi_setup()`, and roll back on failure. When GPIO descriptors are used for chip select, userspace-visible `SPI_CS_HIGH` is normalized so GPIO polarity details do not leak directly into the ABI.

## Dependencies
This driver depends on the SPI core transfer/setup APIs, the uapi `linux/spi/spidev.h` ioctl ABI, kernel char-device registration, class device creation, user-copy helpers, compat ioctl support, device properties for OF/ACPI match validation, list and mutex primitives, module parameters, and hotplug/udev or mdev to create device nodes from the class device.

## Integration points
The SPI core binds this as an SPI driver named `spidev`. It intentionally matches only allowlisted SPI IDs, OF compatibles, and ACPI IDs rather than a raw `"spidev"` device-tree compatible. OF match-data uses `spidev_of_check()` to reject device trees that describe the Linux implementation name directly. ACPI `SPT0001` through `SPT0003` are accepted for development/testing with a warning. Userspace integrates through `/dev/spidevB.C`, `read()`, `write()`, `SPI_IOC_*` ioctls, and the fixed char major.

## Risks
This driver gives userspace direct access to an SPI bus, so incorrect mode flags such as `SPI_NO_CS`, `SPI_3WIRE`, `SPI_READY`, or `SPI_CS_HIGH` can disrupt shared-bus devices. The global minor space is only 32 entries in this source, so systems with many exposed devices can fail probe with `-ENODEV`. `bufsiz` bounds each read/write and the combined aligned TX/RX bounce-buffer usage of message ioctls; large userspace messages fail with `-EMSGSIZE`. The device-removal path relies on `spi_lock` and `device_list_lock` ordering to let existing file descriptors fail safely without use-after-free. This interface is deliberately not a substitute for a hardware-specific kernel driver, especially on production ACPI systems.

## Test/build signals
Build coverage should include `CONFIG_SPI`, optional `CONFIG_COMPAT`, and the uapi SPI headers. Runtime signals include successful char major/class registration, `/dev/spidevB.C` node creation by hotplug tooling, minor allocation/reuse across bind/unbind, read/write transfer success and `-EMSGSIZE` limits, `SPI_IOC_MESSAGE(N)` full-duplex behavior with aligned bounce-buffer accounting, ioctl rollback after failed `spi_setup()`, compat pointer conversion on 32-bit userspace, direct `"spidev"` OF rejection, and clean `-ESHUTDOWN` behavior after device removal with open descriptors.
