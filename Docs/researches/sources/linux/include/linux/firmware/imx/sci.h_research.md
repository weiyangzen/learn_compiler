# Research: sources/linux/include/linux/firmware/imx/sci.h

## Purpose
This header aggregates i.MX SCU IPC service APIs for system controller integration.

## Important APIs/Data Structures
It includes the base IPC header plus misc, power-management, and resource-management service headers. Declared APIs include general IRQ channel enable, IRQ notifier register/unregister, IRQ group enable, IRQ status retrieval, and `imx_scu_soc_init()`.

## Control Flow
SCU clients obtain the IPC handle, enable IRQ groups or channels, register notifiers, query status, and perform SoC initialization through SCU firmware calls.

## Dependencies
It depends on `linux/firmware/imx/ipc.h`, `svc/misc.h`, `svc/pm.h`, and `svc/rm.h`.

## Integration Points
i.MX platform initialization, power/resource drivers, interrupt notification users, and misc control paths include this aggregate header.

## Risks
The service headers include each other recursively through guards. Callers must ensure SCU firmware availability before issuing service calls or registering notifiers.

## Test/Build Signals
Build signals are i.MX SCU platform drivers. Runtime signals include SoC init, IRQ notification delivery, IRQ group enable/disable, and PM/RM/misc RPC success.
