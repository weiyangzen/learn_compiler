# Research: sources/linux/include/uapi/linux/tps6594_pfsm.h

## Purpose
This header defines the userspace ioctl ABI for controlling the TPS6594 PMIC pre-configurable finite state machine.

## Important APIs/Data Structures
`struct pmic_state_opt` carries three byte options: GPIO retention, DDR retention, and MCU-only startup destination. Ioctls under `PMIC_BASE` include `PMIC_GOTO_STANDBY`, `PMIC_GOTO_LP_STANDBY`, `PMIC_UPDATE_PGM`, `PMIC_SET_ACTIVE_STATE`, `PMIC_SET_MCU_ONLY_STATE`, and `PMIC_SET_RETENTION_STATE`.

## Control Flow
Userspace opens the PFSM device and sends command ioctls. Simple transition commands carry no payload, while MCU-only and retention setup commands pass `struct pmic_state_opt` to define state behavior.

## Dependencies
The file includes `linux/const.h`, `linux/ioctl.h`, and `linux/types.h`.

## Integration Points
It connects board-management software to the TPS6594 PMIC driver and power-state policy code.

## Risks
State transition commands affect system power rails. Callers must initialize all option fields and use commands only on hardware with a matching PFSM program.

## Test/Build Signals
Build signals include UAPI compilation with ioctl macros. Runtime signals include accepted ioctl calls, correct error returns for unsupported transitions, and hardware-observable PMIC state changes.
