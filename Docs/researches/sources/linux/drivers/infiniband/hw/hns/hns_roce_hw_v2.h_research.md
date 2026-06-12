# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_hw_v2.h

## Purpose

`hns_roce_hw_v2.h` defines the HNS RoCE v2/v3 hardware ABI consumed by `hns_roce_hw_v2.c`. It provides constants, command opcodes, packed hardware context structures, `FIELD_LOC` bitfield aliases, doorbell/WQE/CQE/EQ layouts, command queue payload formats, private v2 state structs, and exported prototypes for v2 bonding/QP helpers.

The header is not a general algorithmic component. Its main role is to make register and DMA-context programming explicit and reusable through the shared `hr_reg_read()`, `hr_reg_write()`, `hr_reg_clear()`, and related accessors.

## Important APIs and Data Structures

- Capability and sizing constants cover inline data, MTT entries, EQ vectors, SRQ/IDX/XRCD limits, page-size support, hop counts, command timeouts, free-MR reserved resources, EQ depths, and HIP08 timing adjustments.
- WQE opcode enums map hardware send and receive opcodes such as SEND, RDMA write/read, atomics, send-with-invalidate, and fast-register PMR.
- Doorbell command enums define SQ, RQ, SRQ, CQ, and CQ notify doorbell commands. `struct hns_roce_v2_db` and `DB_*`/`EQ_DB_*` fields describe 64-bit doorbell payloads.
- CMQ command enum `hns_roce_opcode_type` lists firmware command opcodes for querying versions/caps/resources, configuring global parameters, SGID/SMAC/GMV tables, posting mailbox messages, setting BA-table attributes, function clear, SCCC, ECC query, switch parameters, and bond commands.
- Context structs include `hns_roce_v2_cq_context`, `hns_roce_srq_context`, `hns_roce_v2_qp_context`, `hns_roce_v2_qp_context_ex`, `hns_roce_v2_scc_context`, `hns_roce_v2_mpt_entry`, and `hns_roce_eq_context`.
- CQE and WQE structs include `hns_roce_v2_cqe`, `hns_roce_v2_ud_send_wqe`, `hns_roce_v2_rc_send_wqe`, `hns_roce_v2_wqe_data_seg`, `hns_roce_wqe_frmr_seg`, and `hns_roce_wqe_atomic_seg`.
- CMQ request/response structs include `hns_roce_cmq_desc`, `hns_roce_cmq_req`, `hns_roce_v2_cmq_ring`, `hns_roce_v2_cmq`, query-capability response structs A-F, version/query structs, mailbox status/post structs, SGID/SMAC/GMV table structs, VF switch structs, SCCC clear structs, bond info, and ECC info.
- `struct hns_roce_v2_priv` is the implementation-private container for the HNAE3 handle, CMQ state, external link table, and HIP08 free-MR reserved objects.
- Exported prototypes provide v2 QP destruction, bond client init/uninit, and bond command support. The inline `hns_roce_write64()` gates doorbell writes on reset/disabled-doorbell state.

## Control Flow

The header's definitions are activated by the C implementation in several recurring patterns:

1. The driver allocates or receives a DMA/mailbox buffer typed as one of the context structs.
2. It zeroes the context and writes selected fields via `hr_reg_write()` using the `*_FIELD_LOC` macros from this header.
3. For modify commands, it fills a parallel mask context and clears the same field locations to mark them valid for hardware update.
4. It sends the context through mailbox or CMQ commands using opcode constants from this header.
5. Runtime datapath code formats WQEs and doorbells directly in memory/MMIO using the WQE and DB structures.
6. Polling paths read CQEs using `CQE_*` bitfield macros and translate status/opcodes to RDMA-core work completions.

The header therefore encodes the hardware contract that allows the C file to stay mostly symbolic instead of open-coding bit shifts and masks.

## Dependencies

- Includes `<linux/bitops.h>` for `BIT()` and `GENMASK()` style constants.
- Includes `hnae3.h` for HNAE3 device/client types, reset states, and bond/hash enums used by v2 glue.
- Includes `hns_roce_bond.h` for bond group and bond command declarations.
- Relies on shared HNS RoCE definitions from other included C-file headers, especially `FIELD_LOC`, `hr_reg_*` helpers, `struct hns_roce_dev`, buffer/MTR types, PCI revision constants, HEM type constants, and RDMA core types.
- Uses Linux endian types (`__le16`, `__le32`, `__le64`) because most structures are DMA-visible hardware layouts.

## Integration Points

- `hns_roce_hw_v2.c` consumes almost every structure and bitfield macro in this header when programming contexts and parsing CQEs.
- Generic HNS RoCE code depends on the exported v2 helper prototypes for QP destruction and bond-client lifecycle.
- The HNAE3 client layer is represented through `struct hnae3_handle *handle` in `hns_roce_v2_priv` and through command/bond enums.
- Firmware and hardware CMQ/mailbox protocols are represented by opcode and payload definitions, which must remain synchronized with device firmware.
- RDMA datapath integration is represented by WQE/CQE layouts that must match how the RDMA core's `ib_send_wr`, `ib_recv_wr`, and `ib_wc` data are translated in the C file.

## Risks

- The header is a dense hardware ABI. Any field location, shift, size, or endian annotation error can produce valid C code that programs invalid hardware state.
- Some structs are exact DMA/mailbox layouts; adding padding, changing member order, or using native-endian fields would break the firmware contract.
- Field aliases have overlapping or revision-dependent meanings, especially QPC extended fields and HIP08/HIP09 differences. Call sites must gate use by capability and revision.
- Many size constants are used in capability derivation and allocation. A mismatch between header constants and firmware expectations can cause underallocation, table overflow, or invalid hop/page programming.
- Doorbell helpers intentionally suppress writes during reset using HNAE3 reset state. Any caller bypassing `hns_roce_write64()` or related guarded paths can race device reset.
- `FIELD_LOC` macros hide bit arithmetic. They improve readability but make review dependent on matching each macro's high/low bit range to the correct struct member span.

## Test and Build Signals

- A kernel build with this driver enabled is the first signal: it validates struct references, prototypes, enum names, and macro expansion against the rest of the HNS RoCE tree.
- ABI-sensitive changes should be checked with compile-time size/offset assertions or hardware/firmware documentation review; normal unit tests cannot fully validate these layouts.
- Sparse and endian-aware static analysis should be run for assignments to `__le*` fields and unaligned packed data copied from MAC/GID buffers.
- Runtime validation comes from successful CMQ/mailbox exchanges, correct QP/CQ/SRQ creation and querying, successful WQE posting/CQE polling, and stable reset/interrupt behavior on HIP08 and HIP09+ hardware.
- Regression tests should include PF/VF resource query/configuration, GMV versus SGID/SMAC table programming, CQE 32B/64B operation, EQ creation/destruction, and doorbell/record-doorbell paths.
