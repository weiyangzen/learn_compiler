# Research: sources/linux/drivers/scsi/bnx2fc/Kconfig

## Purpose
This Kconfig fragment declares the `SCSI_BNX2X_FCOE` option, enabling QLogic/Broadcom 57xx FCoE offload support as built-in, module, or disabled.

## Important APIs/Data Structures
The exported build option is:

- `config SCSI_BNX2X_FCOE`: a `tristate` option labeled "QLogic FCoE offload support".

It declares dependencies on `PCI`, `LIBFC`, and `LIBFCOE`, and selects networking/Broadcom support symbols: `NETDEVICES`, `ETHERNET`, `NET_VENDOR_BROADCOM`, and `CNIC`.

## Control Flow
There is no runtime control flow. Kconfig resolution decides whether `CONFIG_SCSI_BNX2X_FCOE` is unset, built into the kernel, or built as a module. The corresponding Makefile uses the result to include `bnx2fc.o`.

## Dependencies
The option requires PCI and the Fibre Channel/FCoE library layers. It also pulls in Broadcom CNIC networking support because the driver communicates with the network adapter firmware through the CNIC ULP interface.

## Integration Points
The symbol feeds `sources/linux/drivers/scsi/bnx2fc/Makefile`, which builds the multi-object `bnx2fc` module. It also determines whether the module init/exit paths in `bnx2fc_fcoe.c` are compiled into the kernel image or emitted as a loadable module.

## Risks
Incorrect dependencies would produce unresolved symbols or unusable runtime configurations. Since the option selects broad network dependencies, enabling it can enlarge the configured kernel. The help text is minimal and does not enumerate exact supported devices, so users rely on surrounding kernel documentation or device aliases.

## Test/Build Signals
Build signals are Kconfig visibility, successful `oldconfig/menuconfig` resolution, and successful compilation with `CONFIG_SCSI_BNX2X_FCOE=m` or `=y`. Runtime signal is that the built driver can register with CNIC and the FCoE transport.
