# Research: sources/linux/drivers/scsi/lpfc/lpfc_hw4.h

## Purpose
Defines the SLI-4 hardware contract used by the `lpfc` Fibre Channel/FCoE/NVMe driver. The file is a wire-format and register-layout header: it gives the driver packed command, completion, queue, mailbox, async-event, scatter/gather, WQE, FCF, resource, diagnostic, and transceiver structures plus bitfield access macros needed to program Emulex/Broadcom adapters.

## Important APIs/Data Structures
The generic bitfield helpers `bf_get`, `bf_get_le32`, `bf_get_be32`, `bf_set`, and `bf_set_le32` depend on each hardware field defining matching `_SHIFT`, `_MASK`, and `_WORD` macros. Small helper macros such as `get_wqe_reqtag`, `get_wqe_tmo`, `set_job_ulpstatus`, and `set_job_ulpword4` bridge legacy IOCB-style code to SLI-4 WQE/CQE storage.

Core capability and register structures include `struct lpfc_sli_intf`, `struct lpfc_asic_id`, `struct lpfc_sli4_flags`, `struct lpfc_register`, and constants for SLI family, if_type, virtual functions, PCI functions, BAR offsets, semaphore/status/control registers, interrupt masks, doorbells, bootstrap mailbox registers, alignment, queue page counts, and reset or dump requests.

Queue and completion formats are represented by `struct lpfc_eqe`, `struct lpfc_cqe`, `struct lpfc_wcqe_complete`, `struct lpfc_wcqe_release`, `struct sli4_wcqe_xri_aborted`, `struct lpfc_rcqe`, `struct lpfc_rqe`, and `struct lpfc_bde4`. These define valid bits, CQE codes, status values, request tags, XRI abort metadata, receive status, FCoE SOF/EOF values, queue IDs, and released-entry accounting.

Mailbox layout starts with `struct lpfc_sli4_cfg_mhdr`, `union lpfc_sli4_cfg_shdr`, and `struct mbox_header`. The large `struct lpfc_mqe` union embeds concrete mailbox payloads for queue create/destroy, SGL posting, object read/write, firmware config, resource extents, VFI/VPI/FCFI registration, feature negotiation, read revision/config, controller attributes, link diagnostics, beaconing, congestion buffers, host data, trunk mode, memory dump, RAS firmware logging, and NOP. `struct lpfc_mcqe` defines mailbox completion status and async trailer fields.

Queue-create command structures include `eq_context`, `cq_context`, `wq_context`, `rq_context`, and `mq_context` plus `lpfc_mbx_eq_create`, `lpfc_mbx_cq_create`, `lpfc_mbx_cq_create_set`, `lpfc_mbx_wq_create`, `lpfc_mbx_rq_create`, `lpfc_mbx_rq_create_v2`, `lpfc_mbx_mq_create`, and `lpfc_mbx_mq_create_ext`. They encode ring sizes, entry sizes, page arrays, associated EQ/CQ IDs, doorbell formats, DPP data, autovalid settings, and async-event subscriptions.

Data movement definitions include `struct dma_address`, `enum ulp_bde64_word3`, `struct ulp_bde64_le`, `struct ulp_bde64`, `struct sli4_sge`, `struct sli4_sge_le`, `struct sli4_sge_diseed`, `struct sli4_hybrid_sgl`, and `struct fcp_cmd_rsp_buf`. They describe DMA addresses, BDE/BLP types, SGE offsets, DIF/DIX seed fields, encryption/protection SGEs, and command/response buffer bookkeeping.

Work queue entries are modeled by `struct wqe_common`, `struct wqe_did`, protocol-specific WQE structs, `union lpfc_wqe`, and `union lpfc_wqe128`. Covered operations include FCP initiator read/write/command, FCP target send/receive/response, ELS request/response, BLS response, sequence/broadcast transmit, generic request, abort, XRI create, CMF sync, and raw send frame. Command type and opcode constants map these layouts to hardware WQE command values.

FCoE and fabric records are represented by `struct fcf_record` and related FCF table mailbox structs, while async events use `struct lpfc_acqe_link`, `lpfc_acqe_fip`, `lpfc_acqe_dcbx`, `lpfc_acqe_grp5`, `lpfc_acqe_fc_la`, `lpfc_acqe_misconfigured_event`, `lpfc_acqe_cgn_signal`, and `lpfc_acqe_sli`. The file also defines NVMe PRLI fields, FPIN RDF request/response descriptors, firmware group headers, SLI-4 parameter capabilities, SFF-8472 transceiver EEPROM offsets, and `extern const char *const trunk_errmsg[]`.

## Control Flow
This header does not execute control flow itself; it defines the state machine vocabulary used by the driver. Runtime code reads `LPFC_SLI_INTF` and related registers into `lpfc_sli_intf`/`lpfc_asic_id`, decodes SLI revision, family, and interface type, then chooses the correct BAR offsets, doorbell layout, mailbox style, reset behavior, and queue-create versions.

Initialization flow is reflected in the command structures: the driver brings the port through semaphore/status/control registers, creates or posts the bootstrap mailbox, issues mailbox commands to discover firmware capabilities and SLI-4 parameters, allocates resource extents, creates EQ/CQ/MQ/WQ/RQ queues, posts SGL and header-template pages, registers FCFI/VFI/VPI state, and subscribes an MQ to async events.

I/O flow is represented by WQE and CQE pairs. The driver fills an `lpfc_wqe` or `lpfc_wqe128` variant, sets `wqe_common` fields such as XRI/context tags, command, class, timers, CQ ID, request tag, and command type, rings a WQ doorbell, then consumes `lpfc_wcqe_complete`, `lpfc_wcqe_release`, `lpfc_rcqe`, or XRI-aborted CQEs to complete the request, release resources, or handle unsolicited receives.

Mailbox flow uses `lpfc_mqe` plus `lpfc_mcqe`: command/status fields select a payload in the union, embedded or non-embedded SLI4_CONFIG headers describe request and response lengths, and completion trailers distinguish normal mailbox completions from async events. Async-event flow decodes the trailer code into link, FIP/FCF, DCBX, group5, FC link-attention, SLI, congestion, or misconfiguration structures.

## Dependencies
The file includes UAPI Fibre Channel headers `<uapi/scsi/fc/fc_fs.h>` and `<uapi/scsi/fc/fc_els.h>` for FC frame, ELS, RDF, and FPIN descriptor types. It relies on kernel integer aliases and endian helpers such as `u32`, `uint32_t`, `uint8_t`, `__le32`, `__be32`, `be32_to_cpu`, `le32_to_cpu`, and `cpu_to_le32`.

Several structures embed Linux and SCSI/FCP types declared elsewhere, including `struct list_head`, `dma_addr_t`, `struct fcp_cmnd`, and `struct fcp_rsp`. Bit constants such as `BIT0` through `BIT31`, protocol values such as BG operation constants, and many mailbox commands using this header are supplied by adjacent lpfc and kernel headers/source files.

## Integration Points
This is a central include for lpfc SLI-4 implementation files that allocate queues, program BAR registers, ring doorbells, build mailbox commands, post SGLs, submit WQEs, parse CQEs/MCQEs, process FCoE discovery, negotiate SLI-4 features, handle link events, expose diagnostics, and decode transceiver data.

The register and doorbell constants are integration points with PCI BAR mapping code. The mailbox structs integrate with firmware command submission and completion paths. The WQE/CQE unions integrate with FCP, NVMe, ELS, BLS, and target-mode I/O paths. The RDF/FPIN definitions integrate with Fibre Channel fabric notification handling. FCF and FCFI structures connect FCoE fabric discovery to receive queue registration.

## Risks
The largest risk is layout drift from hardware or firmware specifications. Most fields are raw words with hand-maintained shift/mask metadata, and many unions overlay request and response formats; a wrong mask, endian conversion, array bound, command version, or reserved-word assumption can corrupt firmware commands or misdecode completions.

Endian handling is mixed by design: some structures use native `uint32_t`, some use `__le32` or `__be32`, and helper selection matters. Bitfields inside `struct ulp_bde64` and SFF transceiver code structs are compiler-layout-sensitive, so they must stay aligned with architecture and hardware expectations.

Several structures encode version-dependent or overlapping fields, such as WQ/RQ/CQ create versions, WQE word10 overlaps, FCF resource descriptor lengths, and SLI4 parameter capability bits. Callers must gate these fields on firmware-reported SLI family, if_type, queue version, and feature capability.

Buffer and queue sizing constants are hardware limits. Changing page counts, WQE sizes, immediate BDE limits, mailbox payload sizing, or extent counts without matching allocation logic risks DMA overruns, truncated firmware commands, or failed queue creation.

## Test/Build Signals
Build coverage should include the lpfc driver with SLI-4 support enabled and warnings treated seriously enough to catch struct-size, missing-type, duplicate-macro, or endian annotation problems. Useful compile targets are the lpfc module and any kernel configuration that enables Fibre Channel transport, SCSI, PCI, and NVMe-FC paths used by the driver.

Runtime validation should exercise adapter discovery across SLI families and if_type 0, 2, and 6 paths; mailbox queue creation/destruction; WQ/RQ/CQ/EQ doorbells; FCP initiator I/O; NVMe-FC PRLI and I/O if enabled; FCoE FCF discovery; unsolicited receive handling; XRI abort handling; link up/down async events; congestion/FPIN signaling; firmware dump/reset paths; and transceiver EEPROM reads. Hardware or emulator testing is important because most defects in this header appear as firmware command failures, DMA mapping errors, misrouted interrupts, or incorrectly completed I/O rather than isolated unit-test failures.
