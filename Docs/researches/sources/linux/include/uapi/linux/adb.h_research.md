# Research: sources/linux/include/uapi/linux/adb.h

## Purpose
`adb.h` defines constants for Apple Desktop Bus packet and command encoding. It supports legacy Macintosh ADB controllers, keyboards, mice, tablets, power-management units, and related query packets.

## Important APIs/Data Structures
The header defines command builders `ADB_FLUSH(id)`, `ADB_WRITEREG(id, reg)`, and `ADB_READREG(id, reg)`, bus reset command `ADB_BUSRESET`, device type constants such as `ADB_KEYBOARD` and `ADB_MOUSE`, return codes `ADB_RET_OK` and `ADB_RET_TIMEOUT`, packet-type constants including `ADB_PACKET`, `CUDA_PACKET`, `PMU_PACKET`, and query code `ADB_QUERY_GETDEVINFO`.

## Control Flow
Userspace or driver-facing code formats an ADB command byte from device id and register, sends it to the controller, and interprets packet type and return status. Query packets request device information from controller-specific backends.

## Dependencies
This header has no external includes and is a pure constant/macro ABI surface.

## Integration Points
It integrates legacy PowerPC/Mac userspace utilities and drivers with ADB, CUDA, PMU, and Mac IIC packet channels.

## Risks
Command macros do not validate id or register ranges, so callers must avoid corrupt command bytes. The ABI is legacy and hardware-specific, making test coverage dependent on rare platforms or emulation.

## Test/Build Signals
Signals are successful UAPI inclusion, macro value compatibility with existing tools, and hardware/emulator tests for command encoding, timeouts, and device-info queries.
