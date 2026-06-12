# Research: sources/linux/include/uapi/linux/tdx-guest.h

## Purpose
`tdx-guest.h` defines the Intel TDX guest attestation report ioctl ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `tdx_report_req`; ioctl or command macros `TDX_CMD_GET_REPORT0`; and notable constants/attributes `TDX_REPORTDATA_LEN, TDX_REPORT_LEN, TDX_CMD_GET_REPORT0`.
The header exposes 4 preprocessor definitions, 1 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
a guest fills tdx_report_req reportdata and calls TDX_CMD_GET_REPORT0; the driver returns a fixed-size TDREPORT buffer. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/ioctl.h>, <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
uses linux/ioctl.h and linux/types.h and integrates with the TDX guest device for remote attestation flows. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
reportdata and report lengths are security-sensitive fixed sizes; callers must initialize buffers and protect returned attestation material. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tdx-guest.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
