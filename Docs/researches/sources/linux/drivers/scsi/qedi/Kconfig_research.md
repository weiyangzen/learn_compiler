# Research: sources/linux/drivers/scsi/qedi/Kconfig

## Purpose

`Kconfig` exposes the `CONFIG_QEDI` option for the QLogic FastLinQ iSCSI offload initiator driver. It declares when the driver can be built and which supporting kernel facilities are selected with it.

## Important APIs/Data Structures

- `config QEDI` is a tristate option, so the driver can be built in, built as a module, or disabled.
- The prompt identifies support for QLogic QEDI 25/40/100Gb iSCSI initiator adapters.
- Build prerequisites are `PCI`, `SCSI`, `UIO`, and `QED`.
- Selected facilities include `SCSI_ISCSI_ATTRS`, `QED_LL2`, `QED_OOO`, `QED_ISCSI`, and `ISCSI_BOOT_SYSFS`.

## Control Flow

Kconfig has declarative configuration flow. Enabling `QEDI` makes the build system compile the qedi object from the adjacent `Makefile`; disabling it omits the driver.

## Dependencies

The option depends on PCI device support, the SCSI midlayer, UIO support for the qedi userspace path, and the shared QED core driver. Its selects pull in iSCSI transport attributes, low-latency L2 plumbing, out-of-order TCP support, QED iSCSI operations, and boot sysfs support.

## Integration Points

- `CONFIG_QEDI` drives `obj-$(CONFIG_QEDI)` in `qedi/Makefile`.
- `CONFIG_DEBUG_FS` independently controls whether `qedi_debugfs.o` is linked.
- The selected QED protocol pieces provide the `qedi_ops` implementation consumed by qedi source files.

## Risks

- Missing `UIO` disables the driver even if QED and SCSI are available.
- The file selects several QED protocol features; changes can affect broader QED builds, not only qedi.
- The help text says 41000 Series, so adding support for newer adapters without updating text could mislead users.

## Test/Build Signals

- `CONFIG_QEDI=m` should produce `qedi.ko`.
- `CONFIG_QEDI=y` links the driver into the kernel image.
- Kconfig dependency failures are visible during menuconfig or oldconfig when prerequisites are unset.
