# Research: sources/linux/include/cxl/mailbox.h

## Purpose
This header defines the CXL mailbox command descriptor, mailbox context, and initialization entry point for sending CXL memory-device commands.

## Important APIs and Data Structures
`struct cxl_mbox_cmd` carries opcode, input/output payload pointers, sizes, minimum output validation, polling parameters, and hardware return code. `struct cxl_mailbox` stores host device, enabled and exclusive command bitmaps, payload size, mailbox mutex, wait state, device-specific send callback, and feature capability.

## Control Flow
Drivers initialize the mailbox with `cxl_mailbox_init()`, fill a `cxl_mbox_cmd`, and submit it through the mailbox send path. The send callback writes command registers and payload windows, waits or polls for completion, updates output size and return code, and releases mailbox locking.

## Dependencies
The header depends on RCU wait primitives, CXL feature definitions, and the CXL memory UAPI command IDs.

## Integration Points
CXL memdev, feature discovery, event-log, label, health, and firmware-control code use mailbox commands as their primary device-management transport.

## Risks
Payload sizes must not exceed device mailbox capacity, and output validation must handle variable-length commands. The mutex protects firmware/device mailbox state; bypassing it risks command interleaving. Exclusive commands require policy enforcement.

## Test and Build Signals
Signals include mailbox initialization during CXL probe, command bitmap population, successful fixed and variable output commands, timeout/error return-code handling, and lockdep-clean concurrent mailbox users.
