# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cfg_user.h

## Purpose
This header defines the packed userspace-to-kernel linked-list ABI used by the `qat_adf_ctl` config ioctl. It models sections, key/value pairs, and the top-level request wrapper copied from userspace.

## Important APIs/Data Structures
Important data structures are `adf_user_cfg_key_val`, `adf_user_cfg_section`, and `adf_user_cfg_ctl_data`. The unions with 64-bit padding are also important because they preserve pointer layout across compat handling.

## Control Flow
There is no runtime flow in the header. The control driver traverses these packed linked-list nodes with `copy_from_user()` when importing configuration.

## Dependencies
It depends on shared config constants and string definitions.

## Integration Points
It is the direct data-layout contract between userspace configuration tools and the kernel control path.

## Risks
The main risk is ABI fragility: malformed lists, stale structure layout, or pointer-width mismatches can break import behavior in ways that are only bounded by the driver’s section/key limits.

## Test/Build Signals
Signals are successful ioctl-path compilation and correct userspace import behavior. There are no tests in the header.
