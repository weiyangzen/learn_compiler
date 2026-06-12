# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_msg_arm64.h

## Purpose
Provides arm64 inline hypercall primitives that emulate VMware x86 I/O-port backdoor operations through the arm64 debug communication path. The functions are compiled only for `__aarch64__`.

## Important APIs/data structures
Defines VMware port constants, magic values, x86 I/O encoding bits, `vmware_hypercall1()`, `vmware_hypercall5()`, `vmware_hypercall6()`, `vmware_hypercall7()`, `vmware_hypercall_hb()`, `vmware_hypercall_hb_out()`, and `vmware_hypercall_hb_in()`.

## Control flow
Each helper loads command arguments into fixed arm64 registers, encodes the desired I/O operation in `x7`, executes inline assembly using `mrs xzr, mdccsr_el0`, then copies output register values back to callers. High-bandwidth helpers share a common function and differ only by direction.

## Dependencies
Depends on arm64 register conventions, `asm_inline`, `BIT()`, fixed VMware hypervisor constants, and callers in `vmwgfx_msg.c`.

## Integration points
Included by `vmwgfx_msg.c` alongside the x86 header. It makes the same `vmware_hypercall*` function names available so the messaging code can be mostly architecture-neutral.

## Risks
Register constraints and clobbers must exactly match the hypervisor ABI. The header has no implementation for non-arm64 builds, so it relies on other architecture headers to provide the same names.

## Test/build signals
Build validation requires arm64 vmwgfx compilation. Runtime validation is successful backdoor RPC send/receive and mksGuestStats hypervisor commands on VMware arm64 guests.
