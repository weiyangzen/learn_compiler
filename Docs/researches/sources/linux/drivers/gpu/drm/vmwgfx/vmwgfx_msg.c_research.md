# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_msg.c

## Purpose
Implements VMware backdoor RPC messaging and mksGuestStats registration for vmwgfx. It supports guest info lookup, host logging, a user-facing message ioctl, and hypervisor PFN add/remove/reset operations for stats descriptors.

## Important APIs/data structures
Key data structures are `rpc_channel` and mksGuestStats descriptor pages. Public functions include `vmw_host_get_guestinfo()`, `vmw_host_printf()`, `vmw_msg_ioctl()`, `vmw_mksstat_get_kern_slot()`, `vmw_mksstat_remove_all()`, `vmw_mksstat_reset_ioctl()`, `vmw_mksstat_add_ioctl()`, `vmw_mksstat_remove_ioctl()`, and `vmw_disable_backdoor()`.

## Control flow
RPC flow opens a channel with cookie exchange, sends the message size, writes payload over high-bandwidth backdoor when possible or four bytes at a time otherwise, optionally receives a sized reply, acknowledges receive status, and closes the channel. Stats add allocates an instance descriptor page, pins user stat/info/string pages, writes PFN arrays, registers the descriptor PFN with the hypervisor, and records ownership by process group. Reset removes all hypervisor mappings and frees both user-originating and kernel-internal descriptors.

## Dependencies
Depends on Linux module, slab, confidential-computing checks, hypervisor headers, DRM ioctl types, architecture-specific hypercall headers, and mksGuestStats definitions from `vmwgfx_mksstat.h`.

## Integration points
Used by vmwgfx ioctls for guest-host communication and by kernel timing macros for stats export. Architecture-specific hypercall primitives come from `vmwgfx_msg_x86.h` and `vmwgfx_msg_arm64.h`.

## Risks
Backdoor calls are architecture and hypervisor ABI sensitive. User stats pin pages with long-term pins and rely on precise unwind paths. Several cleanup paths use atomic reserved markers and can return `-EAGAIN` if reset races with add/remove.

## Test/build signals
Build signals include successful x86 and arm64 compilation and disabled-stats builds. Runtime signals are successful `info-get`, host log messages, user message ioctl round trips, and mksGuestStats add/remove/reset without leaked pinned pages.
