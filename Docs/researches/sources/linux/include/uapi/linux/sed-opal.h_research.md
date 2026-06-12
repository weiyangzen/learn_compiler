# Research: sources/linux/include/uapi/linux/sed-opal.h

## Purpose
`sed-opal.h` defines the ioctl ABI for managing TCG Opal self-encrypting drives. It covers ownership, locking ranges, passwords, MBR shadowing, table access, discovery, status, geometry, and reset/revert operations.

## Important APIs/Data Structures
The header defines Opal users, key types, lock states, lock flags, MBR states, and table operations. Structures include `opal_key`, `opal_lr_act`, `opal_lr_react`, `opal_session_info`, `opal_user_lr_setup`, `opal_lr_status`, `opal_sum_ranges`, `opal_lock_unlock`, `opal_new_pw`, `opal_mbr_data`, `opal_mbr_done`, `opal_shadow_mbr`, `opal_read_write_table`, `opal_status`, `opal_geometry`, `opal_discovery`, and `opal_revert_lsp`. Ioctls `IOC_OPAL_*` cover the full management operation set.

## Control Flow
Userspace opens a block device and issues Opal ioctls to take ownership, activate the locking SP, configure users and locking ranges, lock/unlock ranges, manage MBR shadow state, query status/discovery/geometry, and perform secure erase or revert operations. The kernel translates the ioctl payloads into Opal commands sent to the drive.

## Dependencies
The header depends on Linux fixed-width types and ioctl encoding. It is coupled to block device Opal support and the TCG Opal protocol.

## Integration Points
Integration points include block devices exposing Opal support, storage management tools, disk unlock services, installers, and recovery tooling.

## Risks
This ABI handles keys and destructive operations. Incorrect key length/type handling, user/range selection, or revert command usage can permanently lock data or erase access. Discovery/status structures must handle devices with partial or vendor-specific Opal support.

## Test/Build Signals
Signals include UAPI builds, ioctl-number stability checks, mock-drive Opal command tests, status/discovery parsing, lock/unlock integration tests on supported drives, and negative tests for invalid ranges, keys, and destructive operation permissions.

