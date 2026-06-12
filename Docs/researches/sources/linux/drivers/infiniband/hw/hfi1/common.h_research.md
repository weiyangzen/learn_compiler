# Research: sources/linux/drivers/infiniband/hw/hfi1/common.h

## Purpose

This header defines HFI1 values shared between kernel code and user-visible interfaces. It covers protocol versioning, driver capability bitmasks, default capability policy, receive header flag layout, receive type/error classifications, common packet constants, and inline RHF decoding helpers.

## Important APIs/Data Structures

- Capability macros manage `hfi1_cap_mask`, including `HFI1_CAP_KSET`, `HFI1_CAP_USET`, `HFI1_CAP_SET`, `HFI1_CAP_CLEAR`, `HFI1_CAP_LOCK`, and `HFI1_CAP_LOCKED`.
- Capability masks include writable bits, reserved user bits, required kernel bits, default enabled bits, and kernel-to-user propagated bits.
- Receive Header Flags are described with `RHF_*_SHIFT`, `RHF_*_MASK`, and `RHF_*_SMASK` macros for packet length, receive type, eager buffer usage, eager index, DC info, sequence number, offsets, and error bits.
- Inline helpers such as `rhf_to_cpu()`, `rhf_err_flags()`, `rhf_rcv_type()`, `rhf_rcv_type_err()`, `rhf_pkt_len()`, `rhf_egr_index()`, `rhf_rcv_seq()`, `rhf_hdrq_offset()`, `rhf_use_egr_bfr()`, `rhf_dc_info()`, and `rhf_egr_buf_offset()` are used in receive fast paths.

## Control Flow

The header has no standalone runtime flow. It provides small inline extractors used repeatedly while processing receive queue entries. The receive path reads a little-endian RHF, converts it to CPU order, extracts type and length, checks error flags, locates headers and eager buffers, and dispatches by receive type.

## Dependencies

- Includes `<rdma/hfi/hfi1_user.h>` for userspace-facing capability and version definitions.
- Uses external `hfi1_cap_mask` storage defined in `driver.c`.
- RHF helpers are consumed by `driver.c` and other receive-related code.

## Integration Points

- Module parameter handling in `driver.c` enforces capability mutability and exposes capability values to users.
- Character device and userspace context setup use these capability values to decide which features are advertised or allowed.
- Receive interrupt handlers rely on RHF helpers for packet dispatch, error processing, eager buffer addressing, and queue sequencing.

## Risks

- Capability bit placement is shared with userspace; shifting or reserving bits incorrectly can enable unsupported features or hide required ones.
- RHF decode helpers are fast-path and assume exact hardware layout. Incorrect units, especially bytes versus DWORDs, can cause packet parsing, prefetching, or buffer accounting bugs.
- `rhf_to_cpu()` treats the RHF address as a 64-bit little-endian value backed by two 32-bit words; callers must pass a valid aligned RHF location.

## Test/Build Signals

- Build signal comes from driver-wide use of capability and RHF macros.
- Runtime signals include successful userspace context creation, correct reported capability masks, stable receive interrupt processing, and absence of unexpected packet type/error logs.
- Packet-processing tests or live traffic are the strongest signals because most bugs here appear as receive drops, wrong dispatch, or corrupted packet length/header calculations.
