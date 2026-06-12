# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cfg_common.h

## Purpose
This header defines shared config/control ABI constants: string-length bounds, service-type encodings, device-type enums, the userspace-visible `adf_dev_status_info`, and the ioctl numbers for the `qat_adf_ctl` device.

## Important APIs/Data Structures
Important data is `ADF_MAX_DEVICES`, `enum adf_cfg_service_type`, `enum adf_device_type`, `struct adf_dev_status_info`, and the `IOCTL_*` definitions.

## Control Flow
There is no runtime flow in the header, but its enums and packed ABI values are consumed by the control driver, service-map code, and family hw-data that compact service layout into ring-pair bitfields.

## Dependencies
It depends only on basic kernel type and ioctl support.

## Integration Points
It is the common ABI seam between userspace control tools and the kernel control/config implementation, and also a shared enum source for the family and common code.

## Risks
The main risk is ABI drift. Small layout or enum changes here can silently break ioctl consumers or service-map interpretation elsewhere.

## Test/Build Signals
Signals are broad compile coverage across config, service, control, and family code. There are no tests in the header.
