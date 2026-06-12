# Research: sources/linux/drivers/firmware/efi/cper_cxl.c

## Purpose
This file formats CXL protocol error sections embedded in CPER records. It decodes valid agent, device ID, serial number, capability, DVSEC, and error-log fields into kernel log output.

## Important APIs/Data Structures
The only public function is `cxl_cper_print_prot_err()`. It consumes `struct cxl_cper_sec_prot_err`, CXL agent type constants, `PROT_ERR_VALID_*` bits, CXL PCIe-style device IDs, DVSEC trailing data, and CXL RAS capability registers.

## Control Flow
The function checks each valid bit and prints only fields firmware marked valid. Agent address handling switches on agent type, using PCI segment/bus/device/function fields for most agents and RCRB base address for restricted host downstream ports. Variable trailing payloads are interpreted as DVSEC data followed by a CXL RAS error log.

## Dependencies
Dependencies include `linux/cper.h`, CXL event definitions, printk, and hex dump helpers through included headers.

## Integration Points
`cper.c` invokes this function for `CPER_SEC_CXL_PROT_ERR` sections after validating the base payload length. The output participates in the same GHES/APEI firmware-error reporting path as other CPER sections.

## Risks
DVSEC and error-log offsets depend on firmware-provided lengths. The common dispatcher checks only the base structure size, so this function relies on valid trailing lengths to avoid misleading output. Unknown agent types intentionally suppress address/device-specific decoding.

## Test/Build Signals
Build follows `CONFIG_UEFI_CPER` object inclusion. Runtime signals are decoded CXL protocol error logs, including agent type and RAS register fields. Test records should cover each agent type and invalid/unknown agent values.
