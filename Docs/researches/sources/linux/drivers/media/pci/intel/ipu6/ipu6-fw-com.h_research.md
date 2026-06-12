# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-fw-com.h

## Purpose
This header declares the generic IPU6 firmware communication configuration and token-queue APIs. It is the contract between subsystem-specific firmware code and the common syscom queue implementation.

## Important APIs/data structures
`struct ipu6_fw_syscom_queue_config` stores queue depth and token size. `struct ipu6_fw_com_cfg` stores input/output queue arrays, DMEM base offset, firmware-specific data pointer/size, cell readiness/start callbacks, and buttress boot offset. The header declares prepare/open/ready/close/release and send/receive token operations.

## Control flow
The header has no direct control flow. Subsystems fill `ipu6_fw_com_cfg`, call prepare/open to start firmware communication, then use token get/put calls for command and response queues before close/release.

## Dependencies
It forward-declares the firmware communication context and IPU6 bus device. It relies on including C files to provide Linux types for booleans and unsigned integer fields.

## Integration points
`ipu6-fw-isys.c` uses this header to set up ISYS firmware queues. Other IPU6 subsystem firmware clients can share the same generic interface.

## Risks
The callback pointers are mandatory; missing or incorrect callbacks cause prepare/open failure. Queue sizing must match firmware ABI exactly, or producer/consumer indices and token payloads will be misinterpreted.

## Test/build signals
Build signals are successful compilation of generic and ISYS firmware communication code. Runtime signals are syscom READY state and stable token exchange.
