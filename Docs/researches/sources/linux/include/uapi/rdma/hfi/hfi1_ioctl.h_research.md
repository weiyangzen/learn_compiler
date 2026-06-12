# Research: sources/linux/include/uapi/rdma/hfi/hfi1_ioctl.h

## Purpose
Defines HFI1 user character-device ioctl payloads for context allocation, context information, expected TID updates, and base mmap information.

## Important APIs/Data Structures
- `struct hfi1_user_info` carries runtime version, requested capabilities, and context sharing requests.
- `struct hfi1_ctxt_info` reports receive/eager/header queue sizing and context identifiers.
- `struct hfi1_tid_info` describes virtual addresses and TID lists for expected receive registration or free operations.
- `struct hfi1_base_info` reports mmap base offsets for hardware registers, PIO buffers, status pages, events, and SDMA completion rings.

## Control Flow
- User space assigns a context, obtains context information, asks for base mmap offsets, then maps queues/register pages and optionally manages expected TIDs.
- TID update/free ioctls exchange lists of hardware entries that enable optimized receive paths.

## Dependencies
- Includes `<linux/types.h>` and is included by `rdma_user_ioctl.h` for ioctl-number definitions.

## Integration Points
- Works with HFI1 char-device ioctls in `rdma_user_ioctl.h` and constants from `hfi1_user.h`.
- Used by Omni-Path/HFI1 user libraries that bypass generic verbs for low-level packet paths.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Mmap base fields and TID lists are direct user/kernel shared-memory contracts; incorrect sizes or addresses can break queue synchronization.
- Capability negotiation must match the user runtime version to avoid exposing unsupported hardware behavior.

## Test/Build Signals
- Build signal is successful inclusion with `rdma_user_ioctl.h` and `hfi1_user.h`.
- Runtime signals are assigned contexts, valid mmap offsets, and successful TID update/free cycles.

