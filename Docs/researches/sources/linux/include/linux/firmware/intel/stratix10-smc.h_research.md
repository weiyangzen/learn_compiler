# Research: sources/linux/include/linux/firmware/intel/stratix10-smc.h

## Purpose
This header defines Intel SoC FPGA secure monitor call IDs and status values for Stratix10/Agilex firmware services.

## Important APIs/Data Structures
It defines SMC call construction macros, return/status constants, FPGA configuration calls, register read/write/update calls, RSU calls, ECC notification, firmware version, mailbox command, FCS security calls, hardware monitor calls, and asynchronous SMC function IDs.

## Control Flow
Client code passes the defined function IDs to ARM SMCCC calls. Firmware returns status codes such as OK, busy, rejected, error, or RSU error; asynchronous services use poll/notify IDs to complete work.

## Dependencies
It includes `linux/arm-smccc.h` and `linux/bitops.h`.

## Integration Points
Intel FPGA manager, RSU, FCS/security, mailbox, and hardware-monitor service drivers use these constants to communicate with secure firmware.

## Risks
Call numbers are firmware ABI. Using the wrong fast/std/async encoding or mishandling busy/rejected status can corrupt configuration flows or hang service clients.

## Test/Build Signals
Build signals are Intel SoC FPGA firmware service drivers. Runtime signals include FPGA reconfiguration, RSU status/update, register access, FCS requests, hwmon reads, and async polling behavior.
