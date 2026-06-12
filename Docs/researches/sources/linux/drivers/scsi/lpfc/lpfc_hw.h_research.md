# Research: sources/linux/drivers/scsi/lpfc/lpfc_hw.h

## Purpose

`lpfc_hw.h` is the hardware, firmware, and Fibre Channel protocol contract for the Broadcom/Emulex `lpfc` SCSI Fibre Channel driver. It defines well-known Fibre Channel IDs, ring sizes, Common Transport (CT) and Extended Link Service (ELS) payload formats, service-parameter layouts, Fabric Device Management Interface (FDMI) records, mailbox command payloads, IOCB command payloads, adapter register bits, PCI device IDs, and small helper accessors used by the rest of the lpfc driver.

The file is mostly declarative: it does not implement the SCSI data path itself, but it fixes the binary formats and numeric command values that mailbox setup, discovery, login, ELS handling, FDMI registration, diagnostics, and IOCB submission code must use when talking to lpfc adapters and Fibre Channel fabric services.

## Important APIs and Data Structures

The exported API surface is made of constants, structs, unions, typedefs, and a few inline helpers rather than normal functions.

Important constant groups include well-known destination IDs such as `Fabric_DID`, `NameServer_DID`, `FDMI_DID`, and `Bcast_DID`; default fabric timers such as `FF_DEF_EDTOV`, `FF_DEF_ALTOV`, `FF_DEF_RATOV`, and `FF_DEF_ARBTOV`; ring identifiers such as `LPFC_FCP_RING`, `LPFC_EXTRA_RING`, and `LPFC_ELS_RING`; SLI-2 and SLI-3 IOCB sizing constants; CT service types, response codes, reason codes, name-server command codes, and port-type codes; ELS command opcodes; FDMI attribute type and attribute mask constants; mailbox opcodes and mailbox status values; IOCB command opcodes, local reject codes, status codes, and class/parameter constants; link speed constants; PCI vendor and device IDs; and BIU register offsets and bit masks.

The CT and name-server area centers on `struct lpfc_sli_ct_request`, `union CtRevisionId`, and `union CtCommandResponse`. `lpfc_sli_ct_request` contains the CT preamble and a union of payloads for GID, RFT, RNN, RSNN, DA_ID, RSPN, RSPNI, GFF, GFT, and RFF style requests. Size macros such as `GID_REQUEST_SZ`, `RFT_REQUEST_SZ`, `RSPNI_REQUEST_SZ`, and `LPFC_CT_PREAMBLE` derive command buffer lengths from the actual C layouts.

The Fibre Channel service-parameter area defines `struct lpfc_name`, `struct csp`, `struct class_parms`, `struct aux_parm`, and `struct serv_parm`. These structures model WWPN/WWNN names, common service parameters, class 1/2/3 parameters, auxiliary platform-name data, and vendor-version data exchanged during FLOGI, PLOGI, PDISC, and related login flows.

The ELS payload area defines `struct ls_rjt`, `LOGO`, `PRLI`, `PRLO`, `ADISC`, `FARP`, `FAN`, `SCR`, `RNID_TOP_DISC`, `RNID`, `struct RLS`, `struct RLS_RSP`, `struct RRQ`, `struct RTV_RSP`, `RPL`, `RPL_RSP`, `D_ID`, and the umbrella `ELS_PKT` union. Later ELS-related diagnostic and management formats include Link Cable Beacon frames, Read Diagnostic Parameters descriptors and request/response frames, UVEM descriptors, QFPA response data, and VMID/Application Server CT payloads.

The FDMI and management area defines TLV-like attribute structures such as `struct lpfc_fdmi_attr_u32`, `struct lpfc_fdmi_attr_wwn`, `struct lpfc_fdmi_attr_fullwwn`, `struct lpfc_fdmi_attr_fc4types`, and `struct lpfc_fdmi_attr_string`, plus registration containers such as `struct lpfc_fdmi_reg_hba`, `struct lpfc_fdmi_reg_hbaattr`, and `struct lpfc_fdmi_reg_portattr`.

The adapter and firmware command area defines register and identity data including `FF_REGS`, PCI device IDs, JEDEC IDs, Host Attention and Host Control bit definitions, mailbox opcodes, IOCB opcodes, and status values. Buffer descriptor and BlockGuard structures include `struct ulp_bde`, `struct ulp_bde64`, `ULP_BDL`, `struct lpfc_pde5`, `struct lpfc_pde6`, `struct lpfc_pde7`, `struct sli3_bg_fields`, and `struct fcp_irw_ext`.

Mailbox payload structures include `LOAD_SM_VAR`, `READ_NV_VAR`, `WRITE_NV_VAR`, `BIU_DIAG_VAR`, `READ_EVENT_LOG_VAR`, `INIT_LINK_VAR`, `CONFIG_LINK`, `CONFIG_RING_VAR`, `READ_CONFIG_VAR`, `READ_RCONF_VAR`, `READ_SPARM_VAR`, `READ_STATUS_VAR`, `READ_RPI_VAR`, `READ_XRI_VAR`, `READ_REV_VAR`, `READ_LNK_VAR`, `REG_LOGIN_VAR`, `UNREG_LOGIN_VAR`, `REG_VPI_VAR`, `UNREG_VPI_VAR`, `UNREG_D_ID_VAR`, `struct lpfc_mbx_read_top`, `DUMP_VAR`, `struct update_cfg_var`, `struct config_hbq_var`, `CONFIG_PORT_VAR`, `struct config_msi_var`, and `ASYNCEVT_ENABLE_VAR`. `MAILVARIANTS` unifies those command-specific layouts, and `MAILBOX_t` adds mailbox command, status, owner, host-control, and SLI descriptor state.

IOCB payload structures include `PARM_ERR`, `WORD5`, `GENERIC_RSP`, `XR_SEQ_FIELDS`, `ELS_REQUEST`, `RCV_ELS_REQ`, `AC_XRI`, `A_MXRI64`, `GET_RPI`, `FCPI_FIELDS`, `FCPT_FIELDS`, `XMT_SEQ_FIELDS64`, `RCV_SEQ_FIELDS64`, `ELS_REQUEST64`, `GEN_REQUEST64`, `RCV_ELS_REQ64`, `struct rcv_seq64`, `FCPI_FIELDS64`, `FCPT_FIELDS64`, `ASYNCSTAT_FIELDS`, `struct rcv_sli3`, `struct lpfc_hbq_entry`, `QUE_XRI64_CX_FIELDS`, and `struct que_xri64cx_ext_fields`. `IOCB_t` overlays these command variants with the common context, I/O tag, command, status, owner, timeout, class, and SLI-3 extension words.

The only executable helpers in this file are field extractors for BlockGuard status, such as `lpfc_bgs_get_bg_prof`, `lpfc_bgs_get_reftag_err`, and `lpfc_bgs_get_guard_err`, and `lpfc_is_LC_HBA`, which classifies selected PCI device IDs for special handling.

## Control Flow

The header shapes control flow indirectly by defining the values and memory overlays that other lpfc source files use.

During adapter initialization, probe and setup code use the PCI IDs, JEDEC IDs, BAR layout comments, register offsets, attention bits, mailbox command IDs, `PCB_t`, SLI descriptor structures, and `struct lpfc_sli2_slim` to discover adapter type, map register space, configure SLI rings, configure the port, and negotiate resource limits such as max XRIs, RPIs, VPIs, HBQs, and IOCBs.

Mailbox control flow is organized around `MAILBOX_t`. The driver fills `mbxCommand`, selects one member of `MAILVARIANTS`, sets ownership to `OWN_CHIP`, and later consumes `mbxStatus` and the command-specific response fields when ownership returns to the host. Commands such as INIT_LINK, CONFIG_LINK, READ_CONFIG, READ_REV, READ_LNK_STAT, REG_LOGIN, UNREG_LOGIN, CONFIG_HBQ, CONFIG_PORT, CONFIG_MSI, and READ_TOPOLOGY all depend on the exact payload structures in this header.

IOCB control flow is organized around rings and `IOCB_t`. FCP, ELS, generic CT, receive, abort, and target-mode operations select an IOCB opcode from the `CMD_*` constants, fill the corresponding union member, set context and I/O tags, specify class/status/owner fields, and post the IOCB to a command ring. Completion logic interprets `ulpStatus`, `PARM_ERR`, `IOERR_*`, `IOSTAT_*`, RPI/XRI fields, receive descriptors, and optional SLI-3 extension words.

Fibre Channel discovery and fabric registration flows use the CT and ELS structures. FLOGI/PLOGI/PDISC exchange `struct serv_parm`; PRLI/PRLO use `PRLI` and `PRLO`; SCR and RSCN use `SCR` and `D_ID`; link diagnostics use RLS, RTV, RDP, and LCB formats; name-server and FDMI operations use `lpfc_sli_ct_request` and the FDMI TLV structs.

VMID, UVEM, QFPA, RDP, BlockGuard, and security-related constants extend the same pattern: runtime code selects a fabric, mailbox, or IOCB command, constructs one of these wire-format structs, and later decodes the response with the companion masks, shifts, status values, and descriptor tags.

## Dependencies

The header depends on Linux kernel integer, endian, alignment, and packing definitions such as `u8`, `u32`, `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, `__be16`, `__be32`, `__be64`, `__le32`, `__packed`, `__aligned`, `offsetof`, and `struct_group_tagged`. It also depends on the kernel endian bitfield configuration macros `__BIG_ENDIAN_BITFIELD` and `__LITTLE_ENDIAN_BITFIELD`.

It includes `<uapi/scsi/fc/fc_els.h>` for standard ELS definitions used by `ELS_CMD_FPIN` and `ELS_CMD_EDC` on little-endian builds, and it relies on SCSI netlink and PCI constants through `LPFC_NL_VENDOR_ID`, `SCSI_NL_VID_TYPE_PCI`, and `PCI_VENDOR_ID_EMULEX`.

The file assumes nearby lpfc and SLI headers provide some referenced types and helper declarations, including `struct ulp_bde64`, `struct sli4_bls_rsp`, and `lpfc_sli_hbq_count()`. It is therefore not a standalone public header; it is part of the lpfc driver's internal include graph.

Its largest dependency is the firmware and Fibre Channel ABI itself. Many structures are explicitly documented as big-endian wire formats, and the numeric command IDs, descriptor tags, request sizes, register bits, status values, and mailbox layouts must match adapter firmware and FC standards.

## Integration Points

The file integrates with lpfc discovery and login code through `lpfc_name`, `serv_parm`, `PRLI`, `LOGO`, `ADISC`, `SCR`, `D_ID`, and CT name-server payloads. These formats are the bridge between lpfc runtime state and fabric services such as FLOGI, PLOGI, PRLI, RSCN, GID_FT, RFT_ID, RFF_ID, and FDMI registration.

It integrates with SCSI I/O submission through `IOCB_t`, FCP IOCB field layouts, ring constants, SLI command values, BDE/BDL descriptors, BlockGuard protection descriptors, status codes, and local reject codes. Completion and error paths need the same definitions to classify firmware results and translate them into driver behavior.

It integrates with low-level adapter management through `MAILBOX_t`, `MAILVARIANTS`, mailbox opcodes, register definitions, interrupt attention masks, SLI2/SLI3 descriptor blocks, and `struct lpfc_sli2_slim`. These are used by initialization, link bring-up/down, topology reads, resource registration, firmware revision queries, event-log reads, MSI/MSI-X setup, HBQ configuration, and adapter reset/recovery.

It integrates with diagnostics and management tooling through FDMI, MI MIB, RDP, VPD/static-vport dump regions, event-log mailbox payloads, LCB beacon frames, link statistics, port-speed descriptors, SFP optical data descriptors, and VMID/Application Server CT payloads.

`lpfc_is_LC_HBA` integrates PCI ID classification with adapter-specific code paths elsewhere in the driver. The BlockGuard inline accessors integrate hardware BG status words with DIF/DIX error handling without requiring callers to duplicate bit shifts and masks.

## Risks

The highest risk is binary layout drift. Most structs here are hardware, firmware, or Fibre Channel wire formats. Reordering fields, changing integer types, adding padding, or changing packed/aligned attributes can break mailbox commands, IOCB submission, CT/ELS exchanges, FDMI registration, diagnostic descriptors, or DMA buffer interpretation.

Endian handling is delicate. Many layouts use conditional bitfields for big-endian and little-endian builds, while other fields are explicitly `__be16`, `__be32`, `__be64`, or `__le32`. A value that is correct as a host integer in one path may be wrong as a wire-format value in another, especially for ELS opcodes, CT command codes, D_ID fields, and mailbox bitfields.

Union overlays make command selection implicit. `MAILVARIANTS` and `IOCB_t` reuse the same memory for many different command formats. Callers must initialize the correct union member and clear stale words where firmware expects zero or reserved values. Misinterpreting a completion with the wrong overlay can produce invalid status, remote ID, XRI, RPI, or DMA descriptor data.

Size macros are part of the ABI. Values derived with `offsetof` and `sizeof` are safer than literals, but they also mean layout changes immediately alter request lengths. Name-server, FDMI, VMID, UVEM, and RDP commands can be rejected by the fabric if payload sizes no longer match the standard or firmware expectation.

Several declarations are coupled to definitions outside this file. If `struct ulp_bde64`, `struct sli4_bls_rsp`, or `lpfc_sli_hbq_count()` changes in another header, the layouts and size formulas here can change even though this file is untouched.

The header mixes older SLI2/SLI3 definitions with SLI4-related command IDs and descriptors. Compatibility code must select the correct layout and opcode set for the adapter generation, or it may post unsupported IOCBs or mailbox commands.

## Test and Build Signals

Build signals include clean compilation of the lpfc driver with this header included through the normal lpfc include graph, with no missing type definitions, duplicate macro conflicts, bitfield warnings, packed/alignment warnings, or unexpected `sizeof` fallout around `MAILBOX_t`, `IOCB_t`, `PCB_t`, `struct lpfc_sli2_slim`, FDMI attributes, CT requests, and ELS packets.

Cross-endian and cross-architecture build coverage is important because many layouts depend on `__BIG_ENDIAN_BITFIELD` versus `__LITTLE_ENDIAN_BITFIELD`, and DMA descriptor layout depends on external BDE definitions. Any compile-time layout assertions or warnings around mailbox, IOCB, and service-parameter sizes are strong signals for this file.

Runtime adapter bring-up signals include successful mailbox ownership transitions, successful `READ_REV`, `READ_CONFIG`, `CONFIG_PORT`, `CONFIG_RING`, `CONFIG_HBQ`, and `INIT_LINK` flows, expected interrupt attention handling through HA/CA/HC/HS bits, and correct detection of PCI device-specific behavior such as `lpfc_is_LC_HBA`.

Protocol signals include successful FLOGI/PLOGI/PRLI exchanges, correct name-server registration and queries, successful FDMI registration, correct SCR/RSCN handling, valid RDP/LCB diagnostic responses, correct VMID/Application Server CT behavior where enabled, and correct fabric rejection handling through CT and LS_RJT reason codes.

I/O path signals include successful FCP read/write IOCB submission and completion, correct handling of local reject and HBA status codes, correct abort and close-XRI behavior, valid receive-buffer/HBQ handling, and correct BlockGuard/DIF error classification through the BG status helpers.
