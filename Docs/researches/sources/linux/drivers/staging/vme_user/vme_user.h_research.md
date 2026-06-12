# Research: sources/linux/drivers/staging/vme_user/vme_user.h

## Purpose
`vme_user.h` defines the userspace ioctl ABI for the VME user access driver. It provides packed request/response structures for master and slave window configuration, interrupt generation parameters, and ioctl command numbers.

## Important APIs/data structures
`VME_USER_BUS_MAX` limits the driver to one configured bus. `struct vme_master` contains enable state, VME address, window size, address space, cycle flags, and data width. `struct vme_slave` contains the same fields except data width. `struct vme_irq_id` holds interrupt level and status/vector ID. Ioctls are `VME_GET_SLAVE`, `VME_SET_SLAVE`, `VME_GET_MASTER`, `VME_SET_MASTER`, and `VME_IRQ_GEN`, all using magic `0xAE`.

## Control flow
There is no executable control flow in the header. `vme_user.c` copies these structures to/from userspace in `vme_user_ioctl()` and dispatches to generic VME helpers. The packed layout fixes the memory format expected by userspace callers.

## Dependencies
The header assumes Linux fixed-width userspace-visible integer aliases such as `__u32`, `__u64`, and `__u8`, plus ioctl encoding macros included by the implementation or userspace environment.

## Integration points
This file is the ABI boundary between userspace tools and `vme_user.c`. Fields map directly to generic VME attributes from `vme.h`, so userspace must know the same bitmask values for address spaces, cycles, and widths.

## Risks
The ABI exposes internal VME framework attribute bitmasks directly to userspace, which makes future cleanup difficult. Packed 64-bit fields avoid padding differences but can impose unaligned access concerns if copied into differently aligned buffers by external code. There is no ioctl versioning or bounds field, so extension requires new commands or compatible structure reuse.

## Test/build signals
Build success requires command definitions to match the implementation. Runtime signals are successful `copy_from_user()`/`copy_to_user()` paths for each ioctl and correct bridge behavior after user-provided configuration values are passed through.
