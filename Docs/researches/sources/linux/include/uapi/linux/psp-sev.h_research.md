# Research: sources/linux/include/uapi/linux/psp-sev.h

## Purpose
Defines the AMD Secure Encrypted Virtualization platform-management ioctl ABI.

## Important APIs/Data Structures
Exports SEV command identifiers, firmware return codes, status/config/certificate/key payload structs, SNP status/config/VLEK structures, `struct sev_issue_cmd`, and `SEV_ISSUE_CMD` ioctl.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 1 ioctl-style command encodings. Representative structs: `sev_user_data_status`, `sev_user_data_pek_csr`, `sev_user_data_pek_cert_import`, `sev_user_data_pdh_cert_export`, `sev_user_data_get_id`, `sev_user_data_get_id2`, `sev_user_data_snp_status`, `sev_user_data_snp_config`, `sev_user_data_snp_vlek_load`, `sev_user_data_snp_wrapped_vlek_hashstick`, `sev_issue_cmd`. Representative enums: none found in this header. Representative macros: `__PSP_SEV_USER_H__`, `SEV_STATUS_FLAGS_CONFIG_ES`, `SEV_IOC_TYPE`, `SEV_ISSUE_CMD`.

## Control Flow
Userspace fills `sev_issue_cmd` with a SEV command id and pointer to the command-specific payload; the PSP/SEV driver submits the request to firmware and returns both ioctl status and firmware error information.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. Direct includes: `linux/types.h`. Include guard: `__PSP_SEV_USER_H__`. Representative ioctl commands: `SEV_ISSUE_CMD`.

## Integration Points
Used by virtualization managers, firmware provisioning tools, SNP configuration utilities, KVM SEV support, and platform attestation/certificate workflows.

## Risks
This ABI crosses a security boundary. Payload sizes, guest/host physical addresses, firmware error propagation, and deprecated command handling must remain compatible and carefully validated.

## Test/Build Signals
Signals include SEV driver build coverage, userspace compile tests, firmware command smoke tests, SNP status/config tests, invalid address/length rejection, and KVM SEV integration tests.
