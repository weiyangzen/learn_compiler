# Research: sources/linux/arch/x86/include/asm/xen/hypercall.h

## Purpose
Implements the x86 Xen hypercall ABI wrapper layer. It maps C helpers onto the Xen hypercall page and provides typed inline entry points for common Xen operations.

## Important APIs/Data Structures
Core machinery includes `xen_hypercall_func`, register-selection macros, `_hypercall0` through `_hypercall4`, and a large set of inline wrappers for MMU updates, multicalls, scheduling, event-channel, platform, physdev, and Xen MCA operations. It also carries instrumentation includes such as `trace/events/xen.h`.

## Control Flow
Control flow is dominated by inline assembly setup: arguments are marshaled into the architecture-defined registers, the hypercall page entry is invoked, and results/errors are returned to the caller. Higher-level helpers batch operations, prepare descriptors, or translate C structures into Xen ABI payloads before issuing the underlying hypercall.

## Dependencies
Depends on Linux core types, paging and spinlock headers, x86 alternatives/SMAP/nospec helpers, and Xen public interfaces like `xen.h`, `sched.h`, `physdev.h`, `platform.h`, and `xen-mca.h`.

## Integration Points
This is the main low-level syscall-equivalent surface between Linux and Xen on x86. MMU management, event delivery, suspend/shutdown, platform control, and multicall batching all flow through this header’s wrappers.

## Risks
Hypercall wrappers are ABI-critical. Register constraint mistakes, wrong clobber lists, or stale structure layouts can corrupt guest state or crash the hypervisor interface. Because the code sits at the privilege boundary, speculation and SMAP-related details are also security sensitive.

## Test/Build Signals
Build signal is heavy reuse by Xen-enabled x86 code. Runtime signal is successful Xen guest operation across boot, suspend, MMU updates, event channels, and shutdown; instrumentation support via Xen trace events is another integration indicator.
