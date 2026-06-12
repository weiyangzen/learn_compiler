# Research: sources/linux/include/linux/firmware/imx/svc/pm.h

## Purpose
This header defines i.MX SCU power-management service function identifiers and constants.

## Important APIs/Data Structures
`enum imx_sc_pm_func` enumerates power mode, resource power mode, clock, reset, wake, CPU, and low-power configuration functions. Constants define power modes, clock IDs, and parent clock selectors.

## Control Flow
Service wrappers construct SCU RPC messages using these function IDs and constants to control resource power, clock parents/rates, reset state, wake sources, and CPU modes.

## Dependencies
It includes `linux/firmware/imx/sci.h`.

## Integration Points
i.MX clock, power-domain, reset, CPU idle/suspend, and wakeup drivers integrate with SCU firmware through these identifiers.

## Risks
Power and clock constants are firmware ABI. Incorrect use can disable required resources, break wakeup, or produce hard-to-debug boot/suspend failures.

## Test/Build Signals
Build signals are i.MX PM, clock, reset, and power-domain drivers. Runtime signals include clock get/set, resource power transitions, suspend/resume, CPU mode changes, and reset operations.
