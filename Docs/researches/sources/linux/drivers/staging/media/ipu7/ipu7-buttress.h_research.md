# Research: sources/linux/drivers/staging/media/ipu7/ipu7-buttress.h

## Purpose
Declares IPU7 buttress state, power-control descriptors, CSE IPC state, and public hardware-management APIs.

## Important APIs/Data Structures
`struct ipu_buttress_ctrl` describes a subsystem's power/frequency registers, status masks, ratios, dynamic control, clock override, and clock ownership bit. `struct ipu_buttress_ipc` stores IPC completions, NACK fields, receive data, and CSE/driver CSR, doorbell, and data register offsets. `struct ipu_buttress` groups mutexes, CSE IPC state, cached frequency/watchdog/ref-clock fields, and force flags.

## Control Flow
The header only declares flow implemented in `ipu7-buttress.c`, including power, authentication, timestamp, ISR, init/exit, restore, CSI port config, and firmware wakeup functions.

## Dependencies
Includes completion, irqreturn, list, and mutex types; forward-declares `device` and `ipu7_device`.

## Integration Points
Bus PM uses the power APIs. Boot/authentication paths use secure-mode helpers. Firmware command paths use uC wakeups. IRQ registration uses the ISR functions.

## Risks
`ipu_buttress_ctrl` values must match hardware-generation register semantics. The buttress state carries multiple mutex domains; callers must avoid nesting that can deadlock with IPC, auth, or power paths.

## Test/Build Signals
Compile/link tests validate consumers against prototypes. Runtime signals include successful buttress init, PM, CSE IPC, and interrupt delivery.
