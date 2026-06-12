# Research: sources/linux/arch/sparc/include/uapi/asm/envctrl.h

## Purpose
Defines the userspace ioctl contract for SPARC environment-control monitoring devices.

## Important APIs/Data Structures
- Ioctls `ENVCTRL_RD_CPU_TEMPERATURE`, `ENVCTRL_RD_CPU_VOLTAGE`, `ENVCTRL_RD_FAN_STATUS`, `ENVCTRL_RD_WARNING_TEMPERATURE`, `ENVCTRL_RD_SHUTDOWN_TEMPERATURE`, and related board sensor requests expose the device API.
- Return-value constants such as `ENVCTRL_VOLTAGE_POWERSUPPLY_GOOD` and the `ENVCTRL_FAN*_FAILURE_MASK` family encode status bytes returned through `read()` after ioctl selection.

## Control Flow
Applications open `/dev/envctrl`, issue an ioctl selecting a sensor or status class, then `read()` ASCII or status-byte results. The header’s embedded application note documents that stateful two-step flow.

## Dependencies
Depends on `<linux/ioctl.h>`.

## Integration Points
Paired with the SPARC environment-control driver and userspace health-monitoring tools on UltraSPARC systems.

## Risks
The interface is somewhat unusual because ioctls select what a subsequent `read()` returns. That stateful contract is easy for userland to misuse. The header also notes that feature availability is board-dependent, so code must tolerate partial support.

## Test/Build Signals
Build signal is exported header compilation; runtime validation is successful ioctl-plus-read operation against `/dev/envctrl`.
