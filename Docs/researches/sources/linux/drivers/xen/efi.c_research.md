# Research: sources/linux/drivers/xen/efi.c

## Purpose
This file implements EFI runtime service wrappers for Xen paravirtual EFI. Instead of calling firmware directly, Linux routes EFI operations through Xen platform hypercalls and installs those wrappers into the global `efi` runtime table.

## Important APIs/data structures
The major entry point is `xen_efi_runtime_setup()`, which assigns runtime function pointers. Wrappers cover get/set time, wakeup time, variable get/next/set/query, high monotonic count, capsule update/query, and reset. `efi_mem_desc_lookup()` can query Xen firmware info for memory descriptors, and `xen_efi_config_table_is_usable()` validates config-table memory types.

## Control flow
Each wrapper initializes a `xen_platform_op` with `XENPF_efi_runtime_call`, copies arguments into the Xen ABI union, sets guest handles for buffers, performs `HYPERVISOR_platform_op()`, and returns either `EFI_UNSUPPORTED` on hypercall failure or Xen's EFI status. Reset maps EFI reset types to Xen reboot or poweroff. Memory descriptor lookup falls back to native lookup when paravirt EFI is disabled or a Linux EFI memmap is present; otherwise it queries Xen firmware info.

## Dependencies
It depends on Linux EFI runtime structures, Xen platform op ABI, guest-handle macros, Xen reboot support, page-size assumptions, and `efi_enabled()` feature flags.

## Integration points
Architecture EFI setup calls `xen_efi_runtime_setup()` for Xen paravirtual EFI. Generic EFI variable, time, capsule, and reset code then uses the installed function pointers transparently.

## Risks
ABI structure sizes are guarded with `BUILD_BUG_ON`, but runtime buffer validity and Xen status handling remain critical. `efi_mem_desc_lookup()` logs hypercall failure but still fills output from the op union and returns 0, so callers may trust invalid data if Xen fails. Runtime version gates must match EFI spec requirements for variable info and capsules.

## Test/build signals
Build with `CONFIG_XEN_EFI` and EFI on supported architectures. Runtime tests should cover all EFI service wrappers under Xen, variable buffer resizing, unsupported runtime versions, reset type mapping, paravirt memory descriptor lookup, and config table usability decisions for allowed and disallowed EFI memory types.
