# Research: sources/linux/include/uapi/linux/cxl_mem.h

## Purpose
This header defines the ioctl ABI for CXL memory-device command discovery and command submission.

## Important APIs/Data Structures
Ioctls are `CXL_MEM_QUERY_COMMANDS` and `CXL_MEM_SEND_COMMAND`. The command ID enum is generated from `CXL_CMDS` and includes identify, raw, log, firmware, partition, LSA, health, alert, shutdown, timestamp, log capability, clear log, and deprecated poison/media-scan commands. `struct cxl_command_info` reports ID, flags, and input/output sizes. `struct cxl_mem_query_commands` returns supported commands. `struct cxl_send_command` submits command ID, raw opcode fields, return value, and input/output payload descriptors.

## Control Flow
Userspace first queries the live command set, allocates buffers according to fixed or variable sizes, then submits an allowed command with payload pointers. The driver validates command support, exclusivity, reserved fields, sizes, and in some cases payload contents before sending work to hardware.

## Dependencies
The header depends on Linux fixed-width types and ioctl macros; it also uses bit helpers such as `GENMASK` and `BIT` from the broader kernel/UAPI include context.

## Integration Points
It integrates CXL memory device character nodes, management tools, firmware/log/health workflows, and raw mailbox access.

## Risks
Command IDs are append-only ABI. Deprecated commands are still enumerated but flagged. Reserved fields must be zero, payloads are little-endian, variable-length sizes require careful allocation, and exclusive commands can fail with `EBUSY` when the kernel owns a resource.

## Test/Build Signals
Build signals include CXL tooling compiling against the ioctl structs. Runtime signals include two-pass command query behavior, command flag interpretation, successful identify/log/health commands, and expected failure for unsupported, deprecated, exclusive, or malformed requests.
