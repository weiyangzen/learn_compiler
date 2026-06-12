# Research: sources/linux/include/uapi/misc/uacce/uacce.h

## Purpose
Defines the generic User-space-accessible Accelerator Framework (UACCE) ioctl ABI.

## Important APIs/data structures
Exports queue lifecycle ioctls `UACCE_CMD_START_Q` and `UACCE_CMD_PUT_Q`, device capability flag `UACCE_DEV_SVA`, and `enum uacce_qfrt` for queue file region types such as MMIO, DUS, SS, and invalid.

## Control flow
User space opens an accelerator queue, mmaps regions according to queue file region type, starts the queue with ioctl, submits work through mapped regions or device-specific protocols, and releases the queue with PUT.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`.

## Integration points
Used by generic UACCE drivers, vendor extensions such as HiSilicon QM, accelerator runtime libraries, and SVA/IOMMU-capable hardware.

## Risks
mmap region classification and SVA capability reporting are security-sensitive. Queue lifecycle ioctls must coordinate with device reset and process teardown.

## Test/build signals
Signals include UACCE device discovery, queue mmap/start/put tests, SVA capability checks, and vendor accelerator smoke workloads.
