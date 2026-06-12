# Research: sources/linux/drivers/infiniband/ulp/iser/Kconfig

## Purpose
This Kconfig entry defines the kernel configuration symbol for the iSCSI Extensions for RDMA initiator driver, `INFINIBAND_ISER`. It controls whether the `ib_iser` module or built-in object is built.

## Important APIs and Data Structures
The file defines one tristate symbol: `CONFIG_INFINIBAND_ISER`, displayed as `iSCSI Extensions for RDMA (iSER)`. It declares dependencies on `SCSI`, `INET`, and `INFINIBAND_ADDR_TRANS`, and selects `SCSI_ISCSI_ATTRS`. The help text documents that the driver supports iSER over InfiniBand and references RFC 5046 and the InfiniBand annex.

## Control Flow
There is no runtime control flow. At configuration time, Kconfig makes the option visible only when its dependencies are available. If selected as built-in or module, the build system uses the matching Makefile rule to compile `ib_iser`.

## Dependencies
The symbol requires the SCSI subsystem, IP networking, and RDMA address translation support. It selects iSCSI attribute support so the iSER initiator can integrate with the common iSCSI/SCSI userspace-visible attribute model.

## Integration Points
`sources/linux/drivers/infiniband/ulp/iser/Makefile` consumes `CONFIG_INFINIBAND_ISER` through `obj-$(CONFIG_INFINIBAND_ISER) += ib_iser.o`. Higher-level InfiniBand ULP Kconfig menus include this file to expose the option.

## Risks
The configuration only mentions InfiniBand in the user text, while modern RDMA stacks may include broader transports; any semantic expansion would need help text and dependency review. Missing dependencies would cause link/build failures in the iSER objects, so the dependency list is the main maintenance surface.

## Test and Build Signals
Configuration tests should verify `CONFIG_INFINIBAND_ISER=n`, `m`, and `y` where dependencies are enabled. Build output should include or omit `ib_iser.o` accordingly, and selecting the option should also enable `SCSI_ISCSI_ATTRS`.
