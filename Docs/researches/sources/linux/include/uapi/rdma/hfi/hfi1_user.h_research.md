# Research: sources/linux/include/uapi/rdma/hfi/hfi1_user.h

## Purpose
Defines HFI1/Omni-Path low-level userspace constants, event bits, status layout, SDMA request structures, packet headers, and user register indexes.

## Important APIs/Data Structures
- `HFI1_USER_SWMAJOR`, `HFI1_USER_SWMINOR`, and version shifts define userspace ABI versioning.
- `HFI1_CAP_*`, `HFI1_EVENT_*`, `HFI1_STATUS_*`, and receive header entry-size constants define negotiated features and shared status bits.
- `struct hfi1_sdma_comp_entry`, `hfi1_status`, `sdma_req_info`, `hfi1_kdeth_header`, and `hfi1_pkt_header` describe shared rings and packet/SDMA descriptors.
- `enum hfi1_sdma_comp_state`, `sdma_req_opcode`, and `hfi1_ureg` provide state and register-index values.

## Control Flow
- After ioctls establish an HFI1 context, user space maps status/queue areas and checks event/status bits to drive receive and send handling.
- SDMA requests are constructed from `sdma_req_info` plus iovecs; completions are consumed from `hfi1_sdma_comp_entry` rings.
- Event acknowledgements and polling type choices are issued through ioctl macros from `rdma_user_ioctl.h`.

## Dependencies
- Includes `<linux/types.h>` and `<rdma/rdma_user_ioctl.h>`.

## Integration Points
- Pairs with `hfi1_ioctl.h` structures and HFI1 ioctls in `rdma_user_ioctl.h`.
- Provides the shared-memory ABI for HFI1 user libraries below or beside generic RDMA verbs.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Shared status and completion rings require strict memory ordering and exact structure sizes.
- Typographical compatibility such as the exposed `HFI1_RCVDHR_ENTSIZE_32` spelling is ABI once installed.

## Test/Build Signals
- Build signal is user libraries compiling with the expected major/minor version constants.
- Runtime signals are coherent status bits, consumed SDMA completions, and correct packet header interpretation in loopback or fabric tests.

