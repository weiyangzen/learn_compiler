# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/isst_if_common.h

## Purpose
Defines internal constants and callback registration interfaces shared by Intel Speed Select common code and transport modules.

## Important APIs/Data Structures
Constants cover supported PCI device ids, mailbox MSRs, command batch limit, API/driver versions, and device type ids (`ISST_IF_DEV_MBOX`, `ISST_IF_DEV_MMIO`, `ISST_IF_DEV_TPMI`). `struct isst_if_cmd_cb` describes a transport callback, command size, command offset, API version, owner module, command callback, and optional default ioctl handler.

## Control Flow
No runtime flow exists in the header. Transport modules fill a callback structure and register it with `isst_if_cdev_register()`, then unregister on removal.

## Dependencies
Depends on definitions from consumers for `struct file`, `struct module`, `struct pci_dev`, and UAPI command structs such as `struct isst_if_mbox_cmd`.

## Integration Points
Used by `isst_if_common.c`, mailbox PCI/MSR transports, MMIO transport, and TPMI code paths that interact with the SST character device framework.

## Risks
Callback field semantics are central to ioctl safety. Incorrect `cmd_size` or `offset` values would make common multi-command parsing copy the wrong user data. Device type ids must stay aligned with the callback array size.

## Test/Build Signals
Build signals include prototype mismatches between common and transport files. Runtime validation is indirect through successful registration of transport callbacks and correct ioctl dispatch.
