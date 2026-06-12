# Research: sources/linux/drivers/scsi/bnx2i/Kconfig

## Purpose
Adds the kernel configuration option for the bnx2i QLogic NetXtreme II iSCSI offload driver.

## Important APIs/Data Structures
Defines `CONFIG_SCSI_BNX2_ISCSI` as a tristate option named "QLogic NetXtreme II iSCSI support". It declares dependencies on `NET` and `PCI` and selects `SCSI_ISCSI_ATTRS`, `NETDEVICES`, `ETHERNET`, `NET_VENDOR_BROADCOM`, and `CNIC`.

## Control Flow
There is no runtime control flow. During kernel configuration, enabling this symbol allows the build system to compile the bnx2i module or built-in object. The selected symbols ensure the SCSI iSCSI transport attributes and Broadcom CNIC/network support are available.

## Dependencies
The option requires networking and PCI support. It depends on CNIC as the lower-layer offload interface and SCSI iSCSI transport infrastructure through `SCSI_ISCSI_ATTRS`.

## Integration Points
The symbol is consumed by the local `Makefile` as `obj-$(CONFIG_SCSI_BNX2_ISCSI) += bnx2i.o`. The resulting driver registers an iSCSI transport with libiscsi and a CNIC ULP callback table at module initialization.

## Risks
Because the option selects CNIC and Broadcom networking support, dependency changes can affect driver visibility and linkability. If CNIC APIs or iSCSI transport attributes are unavailable despite the selects, the module will fail to build. Kconfig help is concise and does not enumerate every supported PCI device, so users rely on the module description and CNIC probing for exact hardware support.

## Test/Build Signals
Configuration tests should verify `CONFIG_SCSI_BNX2_ISCSI=m` builds `bnx2i.ko`, `=y` links built-in code, and disabled config omits the object. Dependency tests should check menu visibility with and without `NET`/`PCI`, and module load should reach `bnx2i_mod_init` only when CNIC and libiscsi infrastructure are present.
