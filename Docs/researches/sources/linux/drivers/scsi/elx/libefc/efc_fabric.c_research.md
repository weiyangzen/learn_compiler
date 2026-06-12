# Research: sources/linux/drivers/scsi/elx/libefc/efc_fabric.c

## Purpose
Implements fabric, name-server, fabric-controller, and point-to-point node state machines. It performs FLOGI/FDISC, domain attach coordination, name-server registration/discovery, RSCN processing, and P2P winner/login handling.

## Important APIs/Data Structures
- Fabric states: `__efc_fabric_init`, `__efc_fabric_flogi_wait_rsp`, `__efc_vport_fabric_init`, `__efc_fabric_fdisc_wait_rsp`, `__efc_fabric_wait_domain_attach`, `__efc_fabric_idle`.
- Name-server states: `__efc_ns_init`, `__efc_ns_plogi_wait_rsp`, `__efc_ns_wait_node_attach`, `__efc_ns_rftid_wait_rsp`, `__efc_ns_rffid_wait_rsp`, `__efc_ns_gidpt_wait_rsp`, `__efc_ns_idle`, `__efc_ns_gidpt_delay`.
- Fabric-controller states: `__efc_fabctl_init`, `__efc_fabctl_wait_scr_rsp`, `__efc_fabctl_ready`, `__efc_fabctl_wait_ls_acc_cmpl`.
- P2P states: `__efc_p2p_wait_domain_attach`, `__efc_p2p_rnode_init`, `__efc_p2p_wait_flogi_acc_cmpl`, `__efc_p2p_wait_plogi_rsp`, `__efc_p2p_wait_plogi_rsp_recvd_prli`, `__efc_p2p_wait_node_attach`.
- Helpers: `efc_fabric_set_topology`, `efc_fabric_notify_topology`, `efc_p2p_setup`.

## Control Flow
Physical fabric login starts by sending FLOGI. A fabric F_PORT response sets topology to fabric, attaches the domain with the returned FC_ID, starts name-server and optional fabric-controller nodes, then idles. An N_PORT response selects P2P topology, runs winner logic, attaches the domain for the winner, and creates a separate P2P remote node for PLOGI/PRLI.

NPIV vports send FDISC, attach their nport with the returned FC_ID, and then follow the fabric wait path. The name-server node logs in, attaches, sends RFT_ID and RFF_ID, then sends GID_PT to discover FCP ports. GID_PT processing marks missing active nodes, allocates new nodes for discovered ports, and posts refound events. The fabric-controller node sends SCR, receives RSCN, forwards it to the name-server node, and sends LS_ACC.

## Dependencies
Depends on ELS/CT senders in `efc_els.c`, domain attach in `efc_domain.c`, nport attach in `efc_nport.c`, node allocation/transition in `efc_node.c`, and device helpers in `efc_device.c`. It also depends on FC name-server constants and `struct fc_els_flogi`/CT payload layouts.

## Integration Points
`efc_domain.c` creates the fabric node after domain hardware allocation. `efc_nport.c` creates vport fabric nodes. Device states wait for topology notifications from `efc_fabric_notify_topology` when inbound PLOGI arrives before topology is known. Name-server discovery drives regular device node creation and missing/refound events.

## Risks
P2P winner logic depends on correct WWPN extraction and comparison; any endian or field mistake changes which side attaches. RSCN/GID_PT processing allocates an active-node array sized from current lookup count and then mutates node state based on CT payload, so malformed lengths or stale nodes are risky. Delayed GID_PT uses timers and must be cleaned on node free. The source snapshot shows duplicated fragments in several switch blocks, which are build-risk signals.

## Test/Build Signals
Build should validate all state prototypes and FC structure usage. Runtime tests should cover FLOGI to F_PORT, FLOGI to N_PORT P2P winner and loser, FDISC vport attach, name-server RFT_ID/RFF_ID/GID_PT success and failure, RSCN during GID_PT, delayed target RSCN, and shutdown while fabric/name-server nodes are attached.
