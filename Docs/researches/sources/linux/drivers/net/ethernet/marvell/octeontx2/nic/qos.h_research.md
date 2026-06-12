# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/qos.h

## Purpose
`qos.h` defines the shared QoS/HTB offload interface and state for OcteonTX2 NIC scheduling. It describes maximum QoS levels, priorities, leaf queues, queue operations, exported helpers, and software node/config structures.

## Important APIs/Data Structures
The header declares `otx2_setup_tc_htb()`, `otx2_qos_get_qid()`, `otx2_qos_free_qid()`, `otx2_qos_enable_sq()`, `otx2_qos_disable_sq()`, and `otx2_get_txschq_rate_regval()`. Important structures are `otx2_qos_cfg`, `otx2_qos`, and `otx2_qos_node`.

## Control Flow
There is no executable flow except through prototypes. The declarations define how HTB control code asks for class/queue changes and how QoS queue code allocates or disables send queues.

## Dependencies
It depends on Linux types, netdevice, rhashtable, and NIX TX scheduler constants available to including driver files. It forward-uses `struct otx2_nic` and TC HTB structures.

## Integration Points
`qos.c` implements tree and scheduler logic using the structures. `qos_sq.c` implements QoS send queue allocation helpers. `otx2_tc.c` includes this header to dispatch HTB requests.

## Risks
The fixed `OTX2_QOS_MAX_LEAF_NODES` and bitmap sizes are part of queue allocation assumptions. Any change to the node structure must preserve locking and RCU expectations in the implementation. Queue IDs and scheduler queue indices have sentinel values that must not collide with hardware IDs.

## Test/Build Signals
Build signals are matching prototypes between `qos.c`, `qos_sq.c`, and TC setup code. Runtime signals include successful allocation/free of QoS qids, valid class-to-queue lookup, and correct HTB queue counts.
