# Research: sources/linux/include/uapi/linux/sev-guest.h

## Purpose
`sev-guest.h` defines the ioctl ABI for AMD SEV-SNP guest requests. It lets a confidential guest request attestation reports, derived keys, and extended reports from the SNP firmware through the guest driver.

## Important APIs/Data Structures
`struct snp_report_req` and `snp_report_resp` describe attestation report requests and response storage. `struct snp_derived_key_req` and `snp_derived_key_resp` describe derived-key inputs and returned key material. `struct snp_guest_request_ioctl` wraps request/response pointers plus firmware and VMM error reporting. `struct snp_ext_report_req` adds certificate buffer handling for extended reports. Ioctls include `SNP_GET_REPORT`, `SNP_GET_DERIVED_KEY`, and `SNP_GET_EXT_REPORT`; macros split firmware and VMM error fields.

## Control Flow
Userspace opens the SEV guest device, allocates request/response buffers, and issues the relevant ioctl. The kernel validates buffer sizes, communicates with SNP firmware, copies the response back, and reports firmware or VMM errors through the wrapper fields.

## Dependencies
The header depends on Linux fixed-width types and ioctl macros. It is tied to AMD SNP firmware message formats and confidential-computing guest driver behavior.

## Integration Points
Integration points include attestation agents, key release workflows, confidential VM launch infrastructure, certificate retrieval services, and SNP guest kernel support.

## Risks
The ABI carries security-sensitive reports and derived keys. Buffer length negotiation for extended reports must be correct, and callers must distinguish VMM errors from firmware errors. Key derivation inputs must be selected carefully to avoid exposing keys outside intended policy.

## Test/Build Signals
Signals include UAPI builds, ioctl availability checks in SNP guests, attestation report validation, extended-report retry/length tests, derived-key tests, and negative tests for invalid buffers and busy firmware responses.

