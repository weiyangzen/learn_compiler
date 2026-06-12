# Research: sources/linux/include/linux/firmware/imx/svc/misc.h

## Purpose
This header defines i.MX SCU miscellaneous service function identifiers and helper APIs.

## Important APIs/Data Structures
`enum imx_misc_func` enumerates misc service operations such as set/get control, set max DMA group, SECO image loading/authentication, debug out, waveforms, OTP fuse read/write, button status, and general IRQ channel operations. APIs include `imx_sc_misc_set_control`, `imx_sc_misc_get_control`, and `imx_sc_pm_cpu_start`.

## Control Flow
Callers wrap misc operations into SCU RPC messages and send them through the base SCI IPC layer, receiving status or returned control values.

## Dependencies
It includes `linux/firmware/imx/sci.h`, relying on the aggregate SCU definitions and guards.

## Integration Points
Platform control, security-controller setup, fuse access, IRQ configuration, and CPU start paths use these misc service declarations.

## Risks
Many functions touch privileged firmware-controlled state. Wrong resource IDs or control values can affect clocks, boot, security, or interrupt behavior.

## Test/Build Signals
Build signals are i.MX SCU misc service users. Runtime signals include successful control get/set, CPU start, fuse access where supported, and IRQ channel operations.
