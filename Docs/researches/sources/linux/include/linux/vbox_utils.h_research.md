# Research: sources/linux/include/linux/vbox_utils.h

## Purpose
Declares utility functions for VirtualBox guest support. It centralizes logging helpers, status-code conversion, and access to the global vbox guest device object.

## Important APIs/Data Structures
Exports formatted logging functions `vbg_info`, `vbg_warn`, `vbg_err`, `vbg_err_ratelimited`, and optionally `vbg_debug`; `vbg_status_code_to_errno`; and global device reference helpers `vbg_get_gdev` and `vbg_put_gdev`.

## Control Flow
VirtualBox guest code reports diagnostics through the logging wrappers, converts VMMDev status codes to Linux errno values, obtains a referenced global device for operations needing shared state, and releases it when done.

## Dependencies
Includes `linux/printk.h` and `linux/vbox_vmmdev_types.h`, and forward-declares `vbg_dev`. It depends on VirtualBox guest core code for implementation and global-device lifetime.

## Integration Points
Used by VirtualBox guest drivers and utilities that communicate with the VMMDev interface or need consistent logging and error mapping.

## Risks
Global device access requires correct get/put balancing. Status-code translation must preserve semantic differences between hypervisor errors. Debug logging behavior changes with dynamic debug configuration.

## Test/Build Signals
Build signals are vbox guest driver compilation. Runtime validation includes logging paths, VMMDev error translation, global-device acquisition during probe/remove, and behavior when the guest device is absent.
