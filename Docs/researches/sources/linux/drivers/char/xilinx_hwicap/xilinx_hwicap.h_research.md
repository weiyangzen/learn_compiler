# Research: sources/linux/drivers/char/xilinx_hwicap/xilinx_hwicap.h

## Purpose
Defines the shared data model and protocol constants for the Xilinx HWICAP subsystem. It is the contract layer between the common character frontend and the transport-specific backends.

## Important APIs/Data Structures
- `struct hwicap_drvdata`: central per-device state including cached tail bytes, MMIO base, cdev, backend config, and synchronization fields.
- `struct hwicap_driver_config`: backend vtable for get/set/status/reset operations.
- `struct config_registers`: per-FPGA-family logical register numbering used when constructing configuration packets.
- Packet and command constants such as `XHI_SYNC_PACKET`, `XHI_NOOP_PACKET`, `XHI_CMD_*`, and status masks.
- Inline helpers `hwicap_type_1_read()` and `hwicap_type_1_write()` for encoding configuration packets.

## Control Flow
This header contains no runtime orchestration, but it shapes runtime flow by defining the function-pointer protocol the frontend calls through and the packet encodings used to synthesize ICAP commands. The inline packet constructors are invoked by the frontend during initialization and register reads.

## Dependencies
- Linux type, cdev, platform-device, mutex, and I/O declarations.
- Consumers in `xilinx_hwicap.c`, `buffer_icap.c`, and `fifo_icap.c`.

## Integration Points
Every HWICAP source file in this subset includes this header. It centralizes the backend abstraction, transport-neutral status semantics, and the configuration-packet encoding rules needed for user-visible open/read/write behavior.

## Risks
This file is authoritative for both ABI-adjacent buffering state and hardware protocol constants. Incorrect packet constants or register-number mappings would affect all backends simultaneously. Because many constants are hardware-family-specific, casual cleanup or renaming here carries outsized regression risk.

## Test/Build Signals
Build signals include successful compilation of all HWICAP translation units against these shared definitions. Runtime signals are indirect: successful ICAP synchronization, correct status interpretation, and correct register-read packet formation all depend on this header being accurate.
