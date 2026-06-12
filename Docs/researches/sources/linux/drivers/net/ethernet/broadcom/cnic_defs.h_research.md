# Research: sources/linux/drivers/net/ethernet/broadcom/cnic_defs.h

## Purpose

`cnic_defs.h` is a hardware/firmware contract header for Broadcom/QLogic CNIC offload paths. It defines kernel work queue (KWQ) request opcodes, kernel completion queue (KCQ) response opcodes and statuses, and many packed-looking C structures that mirror firmware contexts for L4/TCP, iSCSI, FCoE, and L5 connection-manager operations. The file is declarative: it does not implement algorithms, but it determines the exact field order, bit positions, and command identifiers that executable CNIC code must use when programming offload engines.

## Important APIs/Data Structures

- KWQ/KCQ opcode macros define the command vocabulary for L2, L4, L5CM, and FCoE ramrods, including connect, close, reset, page offload/update/upload, FCoE function lifecycle, and FCoE connection lifecycle commands.
- `struct l4_kcq` and `struct l4_kcq_upload_pg` describe completion entries returned by firmware, including connection IDs, status, opcodes, layer-code bits, and ramrod-completion flags.
- `struct l4_kwq_close_req`, `struct l4_kwq_connect_req1`, `struct l4_kwq_connect_req2`, `struct l4_kwq_connect_req3`, `struct l4_kwq_reset_req`, `struct l4_kwq_offload_pg`, `struct l4_kwq_update_pg`, and `struct l4_kwq_upload` define the request records used to drive L4 connection setup, teardown, reset, and page-context management.
- Cstorm/Tstorm/Ustorm/Xstorm aggregate and state contexts, such as `cstorm_iscsi_ag_context`, `tstorm_iscsi_ag_context`, `ustorm_iscsi_ag_context`, `xstorm_iscsi_ag_context`, and `xstorm_l5cm_ag_context`, expose firmware-maintained state for queues, sequence tracking, timers, TCP flags, and offload state machines.
- FCoE definitions cover command payloads, FC headers, KCQ/KWQ records, SGL/cache contexts, task context entries, VLAN configuration, storm-specific state sections, `struct fcoe_context`, `struct fcoe_init_ramrod_params`, and `struct fcoe_stat_ramrod_params`.
- iSCSI definitions cover completion and request queue database records, PDU headers, task context entries, L2 out-of-order data, TCP/IP context sections, `struct iscsi_context`, and the storm-specific iSCSI state sections.
- L5CM definitions, including `struct l5cm_conn_addr_params`, connection buffers, hash input, listener data, passive/active connect-state entries, slow-path elements, and terminate variables, describe the connection-manager interface layered over the L4/TCP offload state.
- `enum tcp_ooo_event` and `enum tcp_tstorm_ooo` define out-of-order TCP event encodings used by the iSCSI OOO path.

Most structs use `#if defined(__BIG_ENDIAN)` / `#elif defined(__LITTLE_ENDIAN)` field ordering blocks and paired `*_SHIFT` macros. Those are part of the ABI: consumers must use the defined masks and layout rather than assuming host-independent C struct order.

## Control Flow

There is no runtime control flow in this header. The implied flow is a firmware command protocol:

1. Driver code fills one or more KWQ structures with an opcode, layer code, command-specific fields, and linked-entry flags.
2. Hardware/firmware consumes those KWQ records and updates storm contexts for L4/TCP, iSCSI, FCoE, or L5CM operations.
3. Firmware posts KCQ completions using the opcode and completion-status definitions in this file.
4. Driver and upper-layer protocol code interpret completions and context fields to advance connection lifecycle, task lifecycle, statistics, and cleanup paths.

The three-part L4 connect request layout is an important example: `connect_req1` holds connection identity and TCP options, `connect_req2` carries addressing and sequence/window data, and `connect_req3` carries buffer/window and additional offload parameters. The `LINKED_WITH_NEXT` flag bits define how multi-entry commands are chained.

## Dependencies

- Relies on Linux fixed-width integer aliases such as `u8`, `u16`, `u32`, and DMA/address helper types made available by including kernel code before this header.
- Uses externally defined structures/macros such as `struct regpair` and FCoE KCQE opcode names, which must be supplied by other Broadcom/CNIC firmware-interface headers in the same build context.
- Depends on compile-time endianness macros `__BIG_ENDIAN` or `__LITTLE_ENDIAN`; exactly one valid layout branch must be selected for many records.
- Uses protocol constants and concepts from Ethernet, TCP/IP, iSCSI, and FCoE, but encodes them as hardware-facing fields rather than generic kernel socket structures.

## Integration Points

- CNIC core code can include this file when constructing KWQEs, decoding KCQEs, or managing offloaded iSCSI/FCoE/TCP connection contexts.
- `cnic_if.h` provides the generic `kwqe`/`kcqe` wrapper interface; this file supplies protocol-specific overlays and bit definitions for those queues.
- Broadcom lower drivers such as bnx2/bnx2x provide the hardware queue submission, interrupt, and context-table access paths that make these definitions meaningful.
- Upper-layer protocol drivers for iSCSI, FCoE, RDMA/L4, and connection management depend on these constants remaining synchronized with firmware expectations.
- Build integration is indirect: this header is consumed by C files selected elsewhere; it does not declare a module target itself.

## Risks

- Layout drift is the primary risk. Any field reordering, type-size change, padding change, or mask change can break the firmware ABI even if the C compiler accepts the code.
- Endianness branches duplicate many masks and fields. A change made in only one branch may produce architecture-specific failures.
- Several names are generated-style or reserved fields. They carry hardware meaning even when they look unused; removing or repurposing them can corrupt context programming.
- The file mixes multiple protocol domains. A macro collision or incorrect opcode reuse can route a command or completion to the wrong layer.
- This header is difficult to unit-test directly because most behavior is observable only with matching firmware/hardware or with low-level structure-layout checks.

## Test/Build Signals

- A normal kernel build of the CNIC and dependent Broadcom drivers is the first signal that all referenced types, opcodes, and endian branches are available.
- Compile coverage should include any architectures/configurations relevant to both little-endian and big-endian layout branches.
- Useful low-level checks would include `sizeof`, `offsetof`, and bit-mask assertions against the firmware specification, especially for KWQ/KCQ entries and storm context records.
- Runtime validation requires exercising offload connection setup, page offload/update/upload, close/reset, iSCSI task handling, FCoE ramrods, and KCQ completion decoding on supported hardware or an equivalent firmware test harness.
