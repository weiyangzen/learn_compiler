# Research: sources/linux/drivers/scsi/be2iscsi/be_mgmt.c

## Purpose

`be_mgmt.c` implements management-path firmware commands for the `be2iscsi` driver. It handles vendor bsg flash commands, TCP connect/offload setup, non-embedded mailbox command allocation/execution, EQ delay changes, initiator/interface/network configuration, boot-session discovery and logout sequencing, sysfs display helpers, connection context update WRB formatting, connection invalidate/upload commands, and ICD invalidation used by SCSI error handling.

## Important APIs/Data Structures

The public functions are declared in `be_mgmt.h` and include `mgmt_vendor_specific_fw_cmd()`, `mgmt_open_connection()`, `beiscsi_modify_eq_delay()`, `beiscsi_get_initiator_name()`, interface configuration helpers, boot helpers, sysfs display helpers, connection offload helpers, `beiscsi_invalidate_cxn()`, `beiscsi_upload_cxn()`, and `beiscsi_mgmt_invalidate_icds()`.

The common utility path is `beiscsi_prep_nemb_cmd()`, `beiscsi_exec_nemb_cmd()`, and `beiscsi_free_nemb_cmd()`. These allocate coherent DMA command buffers, prepare firmware command headers, allocate MCC WRBs, attach non-embedded SGEs, notify firmware, wait for completion unless asynchronous, and handle DMA cleanup.

Boot management uses `phba->boot_struct` from `struct beiscsi_hba`, asynchronous MCC tag state, and `beiscsi_boot_process_compl()` to step through reopen session, get session handle, get session info, logout firmware session, and trigger boot sysfs creation.

Network management operates on firmware structures such as `be_cmd_get_if_info_resp`, `be_cmd_set_ip_addr_req`, gateway request/response structures, DHCP request/release structures, VLAN commands, and NIC config response structures.

## Control Flow

Vendor bsg flow starts in `mgmt_vendor_specific_fw_cmd()`: it reads vendor command words from the bsg request, prepares a read- or write-flash command, copies write payload data into the DMA command buffer for writes, allocates an MCC WRB, attaches the non-embedded SGE, notifies firmware, and returns the MCC tag for later completion.

Connection-open flow in `mgmt_open_connection()` validates IPv4/IPv6 destination family, derives the ULP and default PDU queue IDs from the endpoint CID, prepares a TCP connect/offload command, writes destination address/port and endpoint metadata, assigns a completion queue in round-robin fashion, points firmware to default header/data queues and dataout template DMA, applies v1 fields for newer chips, notifies firmware, and returns the MCC tag.

Non-embedded command flow uses `beiscsi_exec_nemb_cmd()`. It serializes mailbox/MCC allocation with `ctrl->mbox_lock`, optionally records async callback and DMA memory state in the MCC tag, rings firmware, then either returns immediately for async commands or waits through `beiscsi_mccq_compl_wait()` and copies any response into a caller buffer.

Interface configuration reads the interface handle with `beiscsi_if_get_handle()`, gets current interface information with `beiscsi_if_get_info()`, and then coordinates static/DHCP/gateway operations. Static configuration releases DHCP if active, clears an existing IP, and optionally sets the new IP/subnet. DHCP configuration clears static IP and gateway settings, then requests stateless IP configuration. Gateway setting first reads and deletes any existing gateway before adding the new one.

Boot discovery is a small state machine. `beiscsi_boot_get_shandle()` performs a synchronous boot target query during probe. If a valid handle exists, `beiscsi_start_boot_work()` in `be_main.c` schedules async boot work. The async command completion callback `beiscsi_boot_process_compl()` advances actions, handles retries, copies session info from non-embedded DMA memory, logs out the firmware boot session, and eventually asks the main file to create the boot kset.

Connection offload helpers `beiscsi_offload_cxn_v0()` and `beiscsi_offload_cxn_v2()` translate negotiated offload parameters into generation-specific context update WRBs. Connection cleanup commands `beiscsi_invalidate_cxn()` and `beiscsi_upload_cxn()` submit embedded MCC commands with cleanup/upload types depending on whether the endpoint is bound to a live connection.

## Dependencies

The file depends on Linux bsg and SCSI iSCSI transport headers plus `be_mgmt.h`, `be_iscsi.h`, and `be_main.h`. It calls MCC/mailbox helpers and firmware command utilities such as `alloc_mcc_wrb()`, `free_mcc_wrb()`, `be_wrb_hdr_prepare()`, `be_cmd_hdr_prepare()`, `embedded_payload()`, `nonembedded_sgl()`, `be_mcc_notify()`, `beiscsi_mccq_compl_wait()`, and `__beiscsi_mcc_compl_status()`.

It also depends on many firmware opcode and request/response structures from command headers, including flash, network, DHCP, gateway, boot target/session, TCP upload, connection invalidate, EQ delay, VLAN, and iSCSI command invalidation formats.

## Integration Points

`be_main.c` calls this file for bsg vendor requests, endpoint TCP connect/offload, boot target discovery, EQ delay tuning, SCSI error invalidation, connection upload/invalidate, and sysfs attribute display. Interface management functions are used by iSCSI transport parameter operations in the broader driver.

The file integrates with firmware through MCC WRBs and with libiscsi-visible state through `struct beiscsi_endpoint`, `struct beiscsi_hba`, and boot sysfs data stored in `phba->boot_struct.boot_sess`.

## Risks

Mailbox tag and DMA buffer ownership are delicate. Async commands store DMA memory in tag state and free it in callbacks, while synchronous commands free after completion unless firmware is busy. Incorrect return-code handling can leak coherent memory or free it while firmware still owns it.

Network configuration has multi-step state transitions. Switching between DHCP and static IP deletes existing IP and gateway state; partial failures can leave firmware configuration changed but not fully updated. `beiscsi_if_get_info()` retries with firmware-provided response length on `-EAGAIN`, so buffer-size handling must remain correct.

Boot work is tag-sensitive and stateful. A mismatched or stale MCC tag, retry exhaustion, non-embedded DMA allocation failure, or callback after port teardown can prevent boot sysfs creation or leave the boot work bit set incorrectly.

Generation-specific context update formatting is easy to regress because v0 and v2 WRBs use different fields and offsets. SCSI EH invalidation also depends on table size (`BE_INVLDT_CMD_TBL_SZ`) and correct CID/ICD pairing from the IO path.

## Test/Build Signals

Build signals include successful compilation against firmware command structures and no prototype mismatches with `be_mgmt.h`. Runtime signals include successful bsg flash read/write command completion, interface handle retrieval, static/DHCP/gateway/VLAN operations through iSCSI transport interfaces, boot target sysfs population after firmware boot discovery, EQ delay updates completing asynchronously, connection open/offload/login success, and SCSI error handling invalidating ICDs without memory leaks or stuck MCC tags.
