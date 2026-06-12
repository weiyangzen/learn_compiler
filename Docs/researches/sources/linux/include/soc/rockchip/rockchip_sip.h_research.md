# Research: sources/linux/include/soc/rockchip/rockchip_sip.h

## Purpose
This header defines Rockchip SIP service and command IDs for secure monitor calls related to suspend and DRAM frequency/control operations.

## Important APIs/Data Structures
It defines `ROCKCHIP_SIP_SUSPEND_MODE`, `ROCKCHIP_SLEEP_PD_CONFIG`, `ROCKCHIP_SIP_DRAM_FREQ`, and DRAM configuration commands such as init, set rate, round rate, set auto self-refresh, get bandwidth, get rate, clear IRQ, set parameter, and set ODT power-down. There are no structs or functions.

## Control Flow
Consumers pass these constants as SMC/SIP function IDs or subcommands to firmware. The control flow occurs in calling code: prepare arguments, invoke secure monitor, and interpret returned values.

## Dependencies
The file is self-contained and has no include dependencies.

## Integration Points
It integrates with Rockchip suspend and DRAM frequency scaling paths that communicate with trusted firmware rather than directly programming all hardware registers.

## Risks
SIP IDs and subcommand values are firmware ABI constants. Changing them or using the wrong command can invoke the wrong secure service. Runtime behavior also depends on firmware support for each command.

## Test/Build Signals
Build signals are Rockchip firmware-call users compiling. Runtime signals include successful suspend configuration, DRAM rate queries/changes, bandwidth reads, and expected firmware return codes.
