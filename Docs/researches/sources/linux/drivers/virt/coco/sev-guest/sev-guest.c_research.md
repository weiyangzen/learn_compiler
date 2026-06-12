# Research: sources/linux/drivers/virt/coco/sev-guest/sev-guest.c

## Purpose
Implements the AMD SEV-SNP guest interface for userspace ioctls and TSM attestation reports. It communicates with the AMD Secure Processor/PSP using SNP guest request messages and optionally supports SVSM attestation service reports.

## Important APIs/Data Structures
Key structures are `struct snp_guest_dev`, `struct snp_msg_desc`, `struct snp_guest_request_ioctl`, `struct snp_req_resp`, `struct snp_report_req`, `struct snp_ext_report_req`, and `struct tsm_report_ops sev_tsm_report_ops`. Main functions are `get_report()`, `get_derived_key()`, `get_ext_report()`, `snp_guest_ioctl()`, `sev_report_new()`, `sev_svsm_report_new()`, and `sev_guest_probe()`.

## Control Flow
Platform probe verifies SNP guest support, allocates and initializes SNP message state with `vmpck_id`, registers TSM report ops, then registers `/dev/sev-guest`. Ioctls copy a request descriptor from userspace, validate message version, dispatch to report/key/extended-report handlers, send encrypted guest requests through `snp_send_guest_request()`, and copy responses back. TSM report generation uses kernel sockptrs to call the extended-report path, validates firmware response headers, extracts the attestation report and optional certificate table, or routes `service_provider=svsm` requests to SVSM attestation.

## Dependencies
Depends on AMD memory encryption and SNP guest messaging (`snp_msg_alloc()`, `snp_msg_init()`, `snp_send_guest_request()`), PSP SEV UAPI headers, `set_memory_decrypted()` for certificate buffers, configfs/TSM reports, SVSM call helpers, and the platform device named `sev-guest`.

## Integration Points
Userspace uses `/dev/sev-guest` ioctls `SNP_GET_REPORT`, `SNP_GET_DERIVED_KEY`, and `SNP_GET_EXT_REPORT`. TSM userspace uses configfs report items, with SEV registered as a provider. The `privlevel_floor` reflects the selected VMPCK/VMPL, and SVSM-only attributes are visible when `snp_vmpl` is active.

## Risks
Sensitive derived-key responses are explicitly zeroed, but all response-copy paths must preserve that behavior. Shared certificate buffers must have encryption restored or intentionally leaked on failure. TSM report extraction trusts firmware-provided sizes after bounds checks; certificate-table truncation is warned and capped. Only one TSM provider can be active, so registration can fail with `-EBUSY`.

## Test/Build Signals
Build with `CONFIG_SEV_GUEST` and `TSM_REPORTS`. Runtime tests should cover non-SNP probe rejection, VMPCK selection, ioctl input validation, report/key/ext-report success and firmware errors, cert length negotiation, TSM configfs report generation, SVSM service-provider paths, and remove cleanup.
