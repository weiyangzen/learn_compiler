# Research: sources/linux/drivers/scsi/lpfc/lpfc_mbox.c

## Purpose
Builds, queues, validates, times, and releases lpfc mailbox commands for SLI2/SLI3/SLI4 hardware. The file translates driver state into firmware mailbox payloads for link setup, topology reads, vport/VFI/VPI/RPI/FCFI registration, resource extent management, dumps, RDP diagnostics, feature negotiation, and SLI4 config commands.

## Important APIs/Data Structures
Key exported helpers include `lpfc_mbox_rsrc_prep`, `lpfc_mbox_rsrc_cleanup`, `lpfc_read_sparam`, `lpfc_reg_rpi`, `lpfc_unreg_login`, `lpfc_reg_vpi`, `lpfc_unreg_vpi`, `lpfc_config_port`, `lpfc_mbox_put`, `lpfc_mbox_get`, `lpfc_mbox_cmpl_put`, `lpfc_mbox_cmd_check`, `lpfc_mbox_dev_check`, `lpfc_mbox_tmo_val`, `lpfc_sli4_config`, `lpfc_sli4_mbox_cmd_free`, `lpfc_sli4_mbx_read_fcf_rec`, `lpfc_request_features`, `lpfc_init_vfi`, `lpfc_reg_vfi`, `lpfc_reg_fcfi`, `lpfc_reg_fcfi_mrq`, and `lpfc_resume_rpi`. Core data structures are `LPFC_MBOXQ_t`, `MAILBOX_t`, `struct lpfc_mqe`, SLI4 mailbox headers, non-embedded mailbox SGE arrays, `struct lpfc_dmabuf`, `struct serv_parm`, PCB/HBQ/ring descriptors, and RDP context buffers.

## Control Flow
Most command builders zero a mailbox, fill command-specific fields, map logical driver IDs through `vpi_ids`, `rpi_ids`, or `vfi_ids` when required, and mark ownership for firmware. Commands that transfer larger payloads allocate DMA buffers through `lpfc_mbox_rsrc_prep` or page-sized non-embedded SLI4 SGEs through `lpfc_sli4_config`; cleanup is paired through `lpfc_mbox_rsrc_cleanup` or `lpfc_sli4_mbox_cmd_free`. Queue helpers add pending commands to `phba->sli.mboxq`, move completed commands to `mboxq_cmpl`, and enforce that callback-driven commands carry a vport. Timeout selection dispatches on mailbox opcode and, for SLI4 config, on subsystem/opcode. RDP diagnostic flow chains page A0 dump completion to page A2 dump, then to link statistics, preserving the DMA buffer until final cleanup.

## Dependencies
Depends on Linux PCI, DMA pool/coherent allocation, mempool, list, spinlock, and SCSI/FC headers. It includes lpfc hardware, SLI, SLI4, discovery, SCSI, netlink, compatibility, logging, and common prototype headers. Many fields and bitfield accessors come from `lpfc_hw*.h` and `lpfc_sli4.h`, while mailbox issue/completion paths depend on SLI transport functions such as `lpfc_sli_issue_mbox`, `lpfc_sli_def_mbox_cmpl`, and `lpfc_sli_wake_mbox_wait`.

## Integration Points
Discovery uses `lpfc_reg_rpi`, `lpfc_unreg_login`, `lpfc_resume_rpi`, and vport/VFI helpers while processing PLOGI/PRLI/LOGO. Initialization and link-management code uses config, init, read topology, clear link attention, heartbeat, MSI, HBQ, ring, and port builders. FCoE and NVMe target paths consume FCFI/MRQ registration helpers. Diagnostic and management paths use dump-region, SFF page, RDP, VPD, static vport, and feature-request commands.

## Risks
Mailbox resource ownership is subtle: generic mailbox DMA buffers, SLI4 embedded commands, and SLI4 non-embedded page SGEs require different cleanup paths. SLI revision differences affect ID translation, payload embedding, link-topology behavior, and RPI allocation. Several functions allocate then issue asynchronous mailboxes; failure paths must drop node references and free mempool objects exactly once. Timeout mistakes can cause false HBA failure detection or long hangs for flash/object operations. Config-port setup writes hardware-visible PCB and SLIM pointer fields, so address calculation and endian conversion are high-risk.

## Test/Build Signals
Build with lpfc enabled across SLI3 and SLI4 configurations, including NPIV, BlockGuard, FCoE, NVMe target, VMID app header, and MRQ options. Useful tests exercise mailbox allocation failure paths, embedded and non-embedded SLI4 config cleanup, vport/VFI/VPI/RPI registration and unregister flows, config-port setup, RDP dump chaining, FCF table reads, timeout classification, and validation that callback mailboxes always carry a vport.
