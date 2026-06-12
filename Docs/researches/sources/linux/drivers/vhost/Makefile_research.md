# Research: sources/linux/drivers/vhost/Makefile

## Purpose
This Makefile maps vhost Kconfig symbols to the vhost subsystem and backend module objects. It builds common vhost code, vring helpers, IOTLB support, and specific backend drivers.

## Important APIs/data structures
Composite module definitions include `vhost_net-y := net.o`, `vhost_scsi-y := scsi.o`, `vhost_vsock-y := vsock.o`, `vhost_vdpa-y := vdpa.o`, and `vhost_iotlb-y := iotlb.o`. Direct objects include `vhost.o` and `vringh.o`.

## Control flow
Kbuild includes each object according to its `CONFIG_VHOST_*` symbol. Backend modules are built when `VHOST_NET`, `VHOST_SCSI`, `VHOST_VSOCK`, or `VHOST_VDPA` is enabled. Common vhost core and IOTLB objects are built when selected by those backends or explicit infrastructure users.

## Dependencies
The file depends on the symbol relationships declared in `drivers/vhost/Kconfig`. Backend source files depend on broader kernel subsystems such as net, target core, vsockets, vDPA, eventfd, and virtio support.

## Integration points
This Makefile is the build glue for vhost kernel acceleration drivers. `iotlb.c` is compiled as `vhost_iotlb.o`, making the generic vhost IOTLB implementation available to vhost and vringh users selected by Kconfig.

## Risks
Object names are part of module names visible to userspace and packaging. New vhost backends must select the proper infrastructure symbols or they may miss common `vhost.o`, `vhost_iotlb.o`, or `vringh.o` support.

## Test/build signals
Expected build signals are module/object outputs matching enabled symbols: `vhost_net.o`, `vhost_scsi.o`, `vhost_vsock.o`, `vhost_vdpa.o`, `vhost.o`, `vringh.o`, and `vhost_iotlb.o`.
