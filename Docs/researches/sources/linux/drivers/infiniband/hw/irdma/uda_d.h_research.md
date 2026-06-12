# Research: sources/linux/drivers/infiniband/hw/irdma/uda_d.h

## Purpose
`uda_d.h` defines the hardware descriptor bit layout for UDA send queue entries, UDA QP context fields, address-handle CQP WQEs, multicast-group contexts, and qhash commands. It is a constants-only hardware contract consumed by descriptor-building code.

## Important APIs and Data Structures
There are no functions or structs in this file. Important constant groups include L4 packet type values (`IRDMA_E_UDA_SQ_L4T_*`), inner IP header type values (`IRDMA_E_UDA_SQ_IIPT_*`), UDA SQ fields (`IRDMA_UDA_QPSQ_*`), UDA QP context fields (`IRDMA_UDAQPC_*`), address-vector CQP fields (`IRDMA_UDA_CQPSQ_MAV_*`), multicast-group context/WQE fields (`IRDMA_UDA_MGCTX_*`, `IRDMA_UDA_CQPSQ_MG_*`), and qhash fields (`IRDMA_UDA_CQPSQ_QHASH_*`).

## Control Flow
The file has no runtime control flow. It influences control flow indirectly by determining which bits descriptor writers set before posting WQEs to hardware. For example, `uda.c` uses MAV and multicast fields, while `puda.c` and general send paths use UDA SQ field masks.

## Dependencies
The macros depend on Linux bitfield helpers such as `BIT_ULL` and `GENMASK_ULL`, and on common QP context masks like `IRDMAQPC_RCVTPHEN` that are declared in lower-level hardware definition headers. It must be included after those definitions are available.

## Integration Points
`uda.c` uses these masks to build AH and multicast CQP WQEs. `puda.c` uses UDA SQ/QP context fields when creating PUDA QPs and posting privileged datagram sends. `uk.c` and other send paths rely on shared opcode and bitfield names from this hardware-layout family.

## Risks
The risk profile is high because a single incorrect mask, line selector, or field alias can silently corrupt hardware descriptors. Several fields reuse common QP masks through aliases, which keeps definitions compact but makes changes to shared masks affect UDA behavior. The unusual `IRDMA_UDA_CQPSQ_QHASH_` name is easy to overlook in reviews.

## Test/Build Signals
Compile-time validation catches missing macro dependencies but not semantic bit placement errors. Meaningful validation requires exercising AH creation, multicast create/modify/destroy, UDA sends on Gen1 and newer hardware, qhash programming, VLAN and IPv4/IPv6 paths, and checking hardware/FW completion status for descriptor parameter errors.
