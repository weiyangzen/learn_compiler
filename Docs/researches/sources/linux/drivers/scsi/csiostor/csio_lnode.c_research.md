# Research: sources/linux/drivers/scsi/csiostor/csio_lnode.c

## Purpose
`csio_lnode.c` implements FCoE local-node discovery and lifecycle management. It handles firmware FCoE link and remote-device events, maintains lnode state machines for physical and NPIV ports, issues mailbox commands to bring FCoE links up/down and read FCF/VNP data, submits ELS/CT management work requests, and performs FDMI registration.

## Important APIs/Data Structures
Global tunables are `csio_fcoe_rnodes` and `csio_fdmi_enable`. Public entry points include `csio_fcoe_fwevt_handler()`, `csio_is_lnode_ready()`, `csio_lnode_state_to_str()`, `csio_lnode_lookup_by_wwpn()`, `csio_get_phy_port_stats()`, `csio_scan_done()`, `csio_notify_lnodes()`, `csio_disable_lnodes()`, `csio_ln_fdmi_start()`, `csio_lnode_start()`, `csio_lnode_stop()`, `csio_lnode_close()`, `csio_lnode_init()`, and `csio_lnode_exit()`.

Important state includes `struct csio_lnode`, `struct csio_fcf_info`, `struct csio_service_parms`, lnode state functions `csio_lns_uninit`, `csio_lns_online`, `csio_lns_ready`, and `csio_lns_offline`, and FDMI/CT payload helpers for `struct fc_ct_hdr` and FDMI attributes.

## Control Flow
Firmware `FW_FCOE_LINK_CMD` events are decoded as link up or link down. Link up looks up or creates the lnode for the VNP, records FCF/VNP flow IDs, and posts `CSIO_LNE_LINKUP`. The uninit/offline states move to online, read FCF data for physical lnodes, read VNP parameters, and wait for fabric initialization. RDEV firmware events are decoded from `CPL_FW6_PLD`, matched to an lnode by VNP ID, confirmed as rnodes, translated into lnode events when fabric events apply, and then handed to the rnode state machine.

When an lnode reaches ready, it emits FC transport link-up async events. Link down, hardware stop, reset, remove, and close fan out events to child NPIV lnodes and all rnodes. `csio_lnode_start()` sends FCoE link-up mailbox commands for physical lnodes; `csio_lnode_stop()` posts down events and sends link-down commands.

FDMI starts with DHBA, then DPRT, RHBA, and RPA management CT requests using a persistent lnode `mgmt_req` and DMA buffer. Management WR completions arrive through firmware events, are matched in the management active queue, and call the stored completion callback.

## Dependencies
This file depends on Linux kernel allocation, DMA, UTS name, unaligned helpers, SCSI FC transport, FC ELS/FS/GS/MS headers, and local hardware, mailbox, lnode, and rnode contracts. It relies on the work-request layer for ELS/CT WR allocation/issue and on the mailbox layer for FCoE link, VNP, FCF, and statistics commands.

## Integration Points
`csio_init.c` creates lnodes via `csio_lnode_init()` and starts them after SCSI host registration. Hardware state-machine code calls `csio_notify_lnodes()` and `csio_disable_lnodes()`. `csio_mb.c` constructs the mailbox commands consumed here. `csio_rnode.c` receives RDEV events from `csio_fcoe_fwevt_handler()` and calls back into FDMI when the management server rnode is ready.

## Risks
Several paths deliberately drop and reacquire `hw->lock` around operations that can sleep or call transport code; incorrect lock expectations can race state changes. `csio_handle_link_up()` attempts to allocate a new lnode for a new VNP but must correctly select and initialize the returned object. FDMI reuses a single `mgmt_req` per lnode, so overlapping FDMI requests would corrupt callback/payload state. FCF reference counting differs between physical and NPIV lnodes and must match exit paths. Link-down validation drops events when portid/fcfi/vnpi do not match, which protects state but can leave stale nodes if firmware data is inconsistent.

## Test/Build Signals
Build coverage requires FC CT/FDMI structures, mailbox helpers, and work-request APIs. Runtime signals include FCoE link up/down logs, WWPN/WWNN and NPort ID populated after VNP read, FC host attribute updates, SCSI target scan completion after rnodes appear, FDMI CT exchanges to the management server when enabled, correct NPIV lnode creation/removal, and no active management WRs or rnodes left after lnode exit.
