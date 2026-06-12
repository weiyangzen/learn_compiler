# Research: sources/linux/arch/mips/mm/maccess.c

## Purpose
This file provides the MIPS architecture policy for whether `copy_from_kernel_nofault()` is allowed to read from a given source address.

## Important APIs/Data Structures
The only API is `copy_from_kernel_nofault_allowed(const void *unsafe_src, size_t size)`, and the only real data structure is the architecture's virtual-address layout encoded into the high bit test.

## Control Flow
Control flow is trivial: if the highest address bit is set, the address is considered kernel-space and no-fault copying is allowed; otherwise it is rejected as not being a kernel address.

## Dependencies
It depends on the architecture's virtual-address convention and the generic no-fault copy API. Visible compile-time dependencies include `<linux/uaccess.h>`, `<linux/kernel.h>`.

## Integration Points
This helper integrates with generic no-fault probing/copy paths that need an architecture-specific boundary test between user and kernel virtual addresses.

## Risks
The risk is that the heuristic is intentionally blunt. It assumes the kernel/user split is represented by the top address bit, so any future address-layout change or special segment semantics must keep this predicate in sync or no-fault probing will accept or reject the wrong ranges.

## Test/Build Signals
Build signals are successful compilation into the non-EVA MIPS MM build. Runtime confidence comes from correct acceptance of kernel addresses and rejection of user addresses in no-fault copy helpers.
