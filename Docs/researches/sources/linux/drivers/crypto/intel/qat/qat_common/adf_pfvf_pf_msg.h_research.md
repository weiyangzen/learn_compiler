# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_msg.h

## Purpose
Declares PF-side lifecycle notification helpers and block-message provider callback types for PF-to-VF communication.

## Important APIs/Data Structures
Notification APIs plus `typedef int (*adf_pf2vf_blkmsg_provider)(...)` and provider declarations for capabilities and ring-to-service mapping.

## Control Flow
Header only, with SR-IOV-disabled static stubs for the lifecycle notifiers.

## Dependencies
Includes `adf_accel_devices.h` so the `adf_accel_dev` type is available even in stub builds.

## Integration Points
Included by PF protocol, SR-IOV, and device restart code.

## Risks
Low-risk declaration/stub header; the main subtlety is that non-SR-IOV builds silently no-op the notification APIs.

## Test/Build Signals
Compilation in both SR-IOV and non-SR-IOV configs is the main signal.
