# Research: sources/linux/arch/x86/hyperv/nested.c

## Purpose
This file implements nested-virtualization guest-mapping flush helpers for Hyper-V, allowing Linux to ask the hypervisor to flush nested guest physical mappings.

## Important APIs/Data Structures
- `hyperv_flush_guest_mapping()` flushes an entire guest physical address space.
- `hyperv_fill_flush_guest_mapping_list()` encodes a GFN range into Hyper-V flush-list entries.
- `hyperv_flush_guest_mapping_range()` flushes a list of guest physical ranges using a caller-supplied fill callback.

## Control Flow
- Full-space flush and range flush both require a valid Hyper-V hypercall page and per-CPU input buffer.
- Range flush delegates list construction to the passed callback and then issues `HVCALL_FLUSH_GUEST_PHYSICAL_ADDRESS_LIST`.
- Both paths trace their success/failure result before returning.

## Dependencies
- Depends on Hyper-V hypercall infrastructure and nested-flush request structures from Hyper-V headers.
- Uses local IRQ disabling around access to per-CPU input buffers.

## Integration Points
- Exported for nested virtualization users elsewhere in the kernel.
- Ties into Hyper-V tracepoints for observability.

## Risks
- The range helper is capacity-limited by `HV_MAX_FLUSH_REP_COUNT`; oversized requests must degrade to broader flushing outside this helper.
- Missing hypercall pages or input buffers return `-ENOTSUPP`, so callers need fallback behavior.

## Test/Build Signals
- Runtime validation comes from nested guest memory-management correctness and tracepoint-observed flush operations.
- Exported symbols ensure link-time consumers depend on these helpers.
