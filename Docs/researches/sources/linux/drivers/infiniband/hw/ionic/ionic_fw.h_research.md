# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_fw.h

## Purpose
`ionic_fw.h` defines the driver-visible Ionic RDMA firmware ABI. It provides packed admin command payloads, data-path WQE/CQE/EQE layouts, firmware opcodes, status mappings, memory-region and QP flag conversion helpers, queue-pair state conversion helpers, and hardware-stat descriptor formats.

## Important APIs/Data Structures
Key data-path structures are `struct ionic_sge`, `union ionic_v1_pld`, `struct ionic_v1_cqe`, `struct ionic_v1_base_hdr`, `struct ionic_v1_wqe`, and `struct ionic_v1_eqe`. Admin command structures include `ionic_admin_create_ah`, `ionic_admin_create_mr`, `ionic_admin_create_cq`, `ionic_admin_create_qp`, `ionic_admin_mod_qp`, `ionic_admin_query_qp`, and `struct ionic_v1_admin_wqe`. Statistics use `struct ionic_v1_stat` and `struct ionic_admin_stats_hdr`.

Important helpers include `ionic_mrid()`, `ionic_mrid_index()`, `to_ionic_mr_flags()`, `from_ionic_qp_flags()`, `to_ionic_qp_flags()`, `ionic_to_ib_status()`, `to_ionic_qp_type()`, `from_ionic_qp_state()`, `to_ionic_qp_state()`, `to_ionic_qp_modify_state()`, CQE/EQE field accessors, and WQE sizing helpers such as `ionic_v1_send_wqe_max_sge()`.

## Control Flow
This header has no runtime loop of its own, but it drives multiple control paths. Verbs operations call conversion helpers to translate RDMA core access flags, QP types, and states into firmware values. Datapath code fills `ionic_v1_wqe` bodies and decodes `ionic_v1_cqe` fields using the bit definitions. Admin/control-path code embeds one of the command payload structs in `struct ionic_v1_admin_wqe`, posts it to the admin queue, and interprets `ionic_v1_admin_status`. Stats code reads `ionic_v1_stat` descriptors, normalizes endian fields, and fetches values by type/offset.

## Dependencies
The header depends on kernel bit macros and RDMA verbs enums from `<linux/kernel.h>` and `<rdma/ib_verbs.h>`. It is consumed by the Ionic datapath, control path, memory registration, CQ/QP creation, admin queue, and stats files. The exact packed lengths are enforced with `static_assert()` constants, making compiler layout a build-time ABI check.

## Integration Points
`ionic_datapath.c` uses the WQE/CQE formats, status mappings, opcode enums, and WQE sizing helpers. `ionic_hw_stats.c` uses admin stats commands and stat descriptors. `ionic_ibdev.c` uses capability sizing helpers and QP/state conversion indirectly through ops. Other Ionic files outside this work item are expected to use the admin create/destroy/query structures for AH, MR, CQ, and QP lifecycle.

## Risks
This file is an ABI boundary: field order, endian annotations, packed lengths, and bit positions must match firmware exactly. Several helpers use pointer arithmetic from address zero to compute capacity within a WQE stride; changes must preserve those assumptions. Unsupported or unknown QP states map to `0` in `to_ionic_qp_state()`, which is also reset, so callers need their own validation. Capability/opcode checks must be done by users because the header only defines encodings.

## Test/Build Signals
Build signals include all `static_assert()` payload size checks passing and no duplicate/invalid enum fallout during compilation. Runtime validation should include successful admin create/query/destroy sequences, correct CQE status-to-`ib_wc` mapping, WQE stride/SGL limits matching advertised device attributes, and stats descriptors producing sane named counters.
