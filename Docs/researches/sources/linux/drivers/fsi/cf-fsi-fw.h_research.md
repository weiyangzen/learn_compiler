# Research: sources/linux/drivers/fsi/cf-fsi-fw.h

## Purpose
This header defines the shared memory and firmware-header contract between the Aspeed ColdFire FSI master driver and the `cf-fsi-fw.bin` coprocessor firmware.

## Important APIs/Data Structures
Macros describe firmware layout, header offsets, system signatures, API version, firmware options, boot configuration fields, command/status register encoding, SRAM offsets, arbitration bits, reset/debug counters, and trace buffer tokens.

## Control Flow
The header has no executable flow. `fsi-master-ast-cf.c` writes header boot fields before starting firmware, writes commands to `CMD_STAT_REG`, exchanges command and response data through `CMD_DATA` and `RSP_DATA`, and coordinates GPIO arbitration through `ARB_REG`.

## Dependencies
The contract depends on the firmware binary using the documented big-endian header and command/status layout. It is included by the ColdFire master implementation.

## Integration Points
Offsets such as `HDR_CMD_STAT_AREA`, GPIO register/bit fields, `FW_CONTROL_*`, `CMD_*`, `STAT_*`, and trace constants directly integrate the ARM-side Linux driver with the m68k/ColdFire firmware.

## Risks
Any mismatch in API version, byte order, firmware image signature, or command/status layout prevents the coprocessor master from working. Trace and arbitration fields are tightly coupled to firmware behavior.

## Test/Build Signals
Compile success checks macro availability. Runtime signals are successful firmware signature/API validation, coprocessor startup, command completion statuses, and optional trace output matching these offsets.
