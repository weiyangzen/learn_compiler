# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_imem_ops.h

## Purpose
This header declares the public IMEM operation surface used by WWAN, control-port, flash, and devlink code.

## Important APIs/Data Structures
It exposes port channel operations, control-device write, WWAN session operations, WWAN channel initialization, and devlink SIO open/close/read/write/notify APIs. Constants define blocking read timeout, unregister defer delay, PSI start timeout, boot-close timeout, and supported IP MUX session IDs.

## Control Flow
Callers open a subsystem-specific channel, submit or receive data through the operation matching their interface, and close the channel when the higher layer stops. For devlink, read/write calls are blocking and wrap the internal SIO channel used during ROM/PSI/EBL flashing and coredump transfer.

## Dependencies
It includes `iosm_ipc_mux_codec.h`, which brings in MUX and IMEM types. Declarations reference `struct iosm_imem`, `struct iosm_cdev`, `struct iosm_devlink`, `struct ipc_mem_channel`, SKBs, and MUX protocol enums.

## Integration Points
`iosm_ipc_port.c` uses the port and cdev operations. WWAN code uses the WWAN operations. Flash/devlink code uses the devlink read/write/open/close path.

## Risks
This header is a cross-layer boundary. Changing timeouts, session ranges, or function signatures affects multiple runtime and boot paths.

## Test/Build Signals
Compile coverage should catch signature mismatches. Runtime signals are successful port start/stop, WWAN session setup, devlink blocking reads completing, and no timeout regressions during boot flashing.
