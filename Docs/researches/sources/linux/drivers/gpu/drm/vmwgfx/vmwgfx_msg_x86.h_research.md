# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_msg_x86.h

## Purpose
Provides the x86 VMware hypercall interface include for vmwgfx messaging. It delegates the actual backdoor helpers to the kernel's `asm/vmware.h` when building on i386 or x86_64.

## Important APIs/data structures
This header does not define new functions directly; it exposes the architecture-provided `vmware_hypercall*` helpers to `vmwgfx_msg.c` on x86 builds.

## Control flow
On x86, including this header pulls in the shared VMware backdoor implementation. On other architectures it only supplies include guards, allowing the arm64 header or another architecture-specific path to provide the needed helpers.

## Dependencies
Depends on `asm/vmware.h` for x86 hypercall helpers and on architecture preprocessor defines `__i386__` and `__x86_64__`.

## Integration points
Included by `vmwgfx_msg.c` before the arm64 header so the common messaging implementation can call uniform `vmware_hypercall*` APIs.

## Risks
The file is intentionally thin, so any signature drift in `asm/vmware.h` would surface in `vmwgfx_msg.c`. Non-x86 builds must get complete replacements elsewhere.

## Test/build signals
Successful x86 vmwgfx builds validate the include contract. Runtime signals are working host RPC, guestinfo, logging, and stats hypervisor calls on VMware x86 guests.
