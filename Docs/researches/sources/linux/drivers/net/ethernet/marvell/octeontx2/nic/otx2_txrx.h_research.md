# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_txrx.h

## Purpose
`otx2_txrx.h` declares the OcteonTX2 queue model, RX/TX buffer sizing constants, CQ interrupt defaults, XDP/AF_XDP queue fields, and datapath entry points shared by NIC, representor, QoS, and XSK code.

## Important APIs/Data Structures
Important structures are `queue_stats`, `otx2_rcv_queue`, `sg_list`, `otx2_snd_queue`, `otx2_cq_poll`, `otx2_pool`, `otx2_cq_queue`, and `otx2_qset`. The header defines queue type values `CQ_RX`, `CQ_TX`, `CQ_XDP`, and `CQ_QOS`, buffer macros such as `RCV_FRAG_LEN()`, and prototypes for NAPI, SQE append/flush, and pool refill functions.

## Control Flow
This header has only declarations and the inline helper `otx2_iova_to_phys()`. Runtime flow is established by consumers that allocate queue sets, register NAPI, append SQEs, and refill pools through the declared APIs.

## Dependencies
It depends on kernel Ethernet, IOMMU, VLAN, XDP, and XSK socket driver headers. The queue structures also rely on driver-defined `qmem` and `otx2_nic` types from including files.

## Integration Points
`otx2_txrx.c` implements the declared datapath APIs. `otx2_xsk.c` uses the XSK fields in `otx2_pool` and `otx2_snd_queue`. `qos_sq.c` initializes and frees QoS send queues using `otx2_snd_queue` and pool state. `rep.c` uses `otx2_qset`, CQs, SQs, and `otx2_napi_handler()` for representor traffic.

## Risks
The structure fields are shared across multiple queue lifecycles, so changes can create ABI-like breakage inside the driver. Buffer size macros must maintain hardware alignment and headroom expectations. `otx2_iova_to_phys()` assumes an IOMMU domain pointer accurately represents whether translation is installed.

## Test/Build Signals
Build signals are all users compiling with consistent structure definitions. Runtime signals include correctly sized RX buffers, valid CQ/SQ counts, successful NAPI registration, AF_XDP queue attachment, and no IOMMU translation failures in RX/TX cleanup.
