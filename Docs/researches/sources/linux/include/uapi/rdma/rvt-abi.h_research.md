# Research: sources/linux/include/uapi/rdma/rvt-abi.h

## Purpose
Defines shared userspace ABI structures for the RDMA Verbs Transport helper used by software or HFI/QIB-style providers, primarily receive queue and completion layouts.

## Important APIs/Data Structures
- `RDMA_ATOMIC_UAPI` wraps atomic-like fields in stable UAPI structs.
- `struct rvt_wqe_sge`, `rvt_cq_wc`, `rvt_rwqe`, and `rvt_rwq` define scatter-gather entries, completion records, receive work queue entries, and receive queue state.

## Control Flow
- User space and provider code share receive queue buffers containing `rvt_rwqe` entries and update queue head/tail state in `rvt_rwq`.
- Completions are reported using `rvt_cq_wc`, which embeds the generic `ib_uverbs_wc` layout plus queue-specific metadata.

## Dependencies
- Includes `<linux/types.h>` and `<rdma/ib_user_verbs.h>`.

## Integration Points
- Used by providers built on the RVT core to share common queue-memory ABI with user space.
- Complements provider-specific headers by supplying common receive/completion structures.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Queue head/tail fields are synchronization-sensitive despite being represented as plain UAPI structures.
- The macro-wrapped atomic fields must remain layout-compatible with existing user-space expectations.

## Test/Build Signals
- Build signal is RVT-based provider code compiling with this header.
- Runtime signals are working receive queue posting and CQ completion reporting in provider tests.

