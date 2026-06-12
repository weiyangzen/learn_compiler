# Research: sources/linux/include/uapi/scsi/scsi_bsg_ufs.h

## Purpose
This header defines the UFS transport BSG UAPI for SG_IO v4 userspace requests. It exposes UPIU request/response containers, UIC command support, and advanced RPMB request/reply structures with extended header segment metadata.

## Important APIs and Data Structures
Constants include `UFS_CDB_SIZE`, `UIC_CMD_SIZE`, `enum ufs_bsg_msg_code`, and `enum ufs_rpmb_op_type`. `struct utp_upiu_header` models the first three UPIU dwords either as raw big-endian dwords or named byte/bitfield fields. UPIU payloads are represented by `utp_upiu_query`, `utp_upiu_query_v4_0`, `utp_upiu_cmd`, and `utp_upiu_req`.

The top-level BSG ABI uses `struct ufs_bsg_request` and `struct ufs_bsg_reply`. RPMB-specific support adds `ufs_arpmb_meta`, `ufs_ehs`, `ufs_rpmb_request`, and `ufs_rpmb_reply`.

## Control Flow
Userspace fills a `ufs_bsg_request` with a message code and UPIU request. The kernel driver sends the UPIU or UIC operation to the UFS host/device and returns `ufs_bsg_reply` with `result`, received reply length, and the response UPIU. RPMB flows wrap the same BSG request/reply with EHS metadata carrying RPMB operation fields, nonce, counters, address/LUN, result, and MAC key.

## Dependencies
It includes `asm/byteorder.h` and `linux/types.h`. The header uses endian-dependent bitfield definitions inside `utp_upiu_header`, big-endian UPIU scalar fields, packed RPMB metadata, and fixed-size SCSI CDB storage.

## Integration Points
This interface is consumed by UFS management utilities, test tools, and security/RPMB provisioning flows through SCSI BSG devices. It integrates with UFSHCI and UTP protocol definitions in the kernel driver while remaining independent enough for userspace construction of query, SCSI command, UIC, and RPMB operations.

## Risks
Bitfield layout depends on `__BIG_ENDIAN` or `__LITTLE_ENDIAN`; unsupported build environments hit the preprocessor error path. UPIU fields are wire-endian and must be encoded explicitly. RPMB operations are security-sensitive and can be irreversible, especially write-key and purge operations. Query v4.0 fields differ from earlier query layout, so callers must use the layout matching the target UFS spec.

## Test and Build Signals
Header compilation should be tested on little-endian and big-endian configurations. Functional tests should include benign query reads, UIC command sizing, SCSI command UPIUs with 16-byte CDBs, and RPMB read-counter/read-status paths before write operations. ABI checks should verify packed EHS and ARPMB metadata sizes.
