# Research: sources/linux/include/uapi/linux/tcp_metrics.h

## Purpose
`tcp_metrics.h` defines the TCP metrics generic-netlink family definition. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `tcp_metric_index`; ioctl or command macros `none declared in this header`; and notable constants/attributes `TCP_METRICS_GENL_NAME, TCP_METRICS_GENL_VERSION, TCP_METRIC_MAX, TCP_METRICS_A_METRICS_MAX, TCP_METRICS_ATTR_MAX, TCP_METRICS_CMD_MAX`.
The header exposes 7 preprocessor definitions, 1 named struct/union/enum references, and 35 enum entries or anonymous-enum constants detected from the file.

## Control flow
clients issue GET/DEL commands against TCP_METRICS_GENL_NAME and parse destination, age, tunnel, address, reset, and nested metric attributes indexed by TCP_METRIC_*. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
uses linux/types.h and complements TCP by exposing cached path metrics through generic netlink. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
attributes are extensible and optional; tools must honor *_MAX bounds and not assume every metric is present for every destination. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tcp_metrics.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
