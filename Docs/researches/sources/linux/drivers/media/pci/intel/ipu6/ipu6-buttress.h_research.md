# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-buttress.h

## Purpose
This header declares the buttress control interface used across the IPU6 driver. It defines power-control descriptors, CSE IPC state, buttress global state, bulk IPC messages, and public functions for power, authentication, IRQ, firmware mapping, and timestamp helpers.

## Important APIs/data structures
`struct ipu6_buttress_ctrl` describes frequency and power-status registers for a functional block. `struct ipu6_buttress_ipc` stores completions, NACK metadata, received data, and CSE register offsets. `struct ipu6_buttress` stores mutexes, CSE IPC state, constraints, WDT cache, force-suspend flag, and reference clock. `struct ipu6_ipc_buttress_bulk_msg` describes IPC commands and expected responses. The header declares all public buttress APIs implemented in `ipu6-buttress.c`.

## Control flow
There is no executable flow here, but the structures gate major runtime paths: bus PM uses `ipu6_buttress_ctrl`, authentication uses the IPC structures, top-level IRQ setup uses ISR declarations, and timestamp consumers use TSC declarations.

## Dependencies
It depends on Linux completion, irqreturn, list, and mutex headers, and forward-declares IPU6 device, bus device, firmware, and generic device types.

## Integration points
The header is consumed by `ipu6-bus.c`, `ipu6-buttress.c`, firmware loading code, and auxiliary child drivers. It is the shared contract for secure-mode CSE communication and block power control.

## Risks
Incorrect control descriptors can poll the wrong power bits or write bad frequency ratios. The IPC structure exposes raw register offsets; all users must initialize it exactly once before commands. Changing exported prototypes affects cross-module users in the IPU6 core and ISYS modules.

## Test/build signals
Build signals include successful compilation of bus and buttress users. Runtime signals include working runtime PM, firmware authentication, buttress IRQ dispatch, and timestamp conversion.
