# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_msg.h

## Purpose
Declares the higher-level VF-to-PF messaging APIs and provides no-op stubs in non-SR-IOV builds.

## Important APIs/Data Structures
VF init/shutdown/restart-complete notification, compatibility query, capabilities fetch, and ring-map fetch APIs.

## Control Flow
Header-only compile-time gating through `CONFIG_PCI_IOV`.

## Dependencies
Relies on forward-declared `struct adf_accel_dev` from includers.

## Integration Points
Included by VF bring-up code and common init paths that need to tolerate both PF and VF builds.

## Risks
Feature stubs can hide missing SR-IOV-only behavior in generic call paths if not considered explicitly.

## Test/Build Signals
Compilation in both IOV-enabled and disabled builds.
