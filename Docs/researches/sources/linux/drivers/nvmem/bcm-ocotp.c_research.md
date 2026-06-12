# Research: sources/linux/drivers/nvmem/bcm-ocotp.c

## Purpose
This file implements a Broadcom on-chip OTP controller NVMEM provider with read and program support for two register map variants.

## Important APIs/data structures
`struct otpc_map` describes row width and data register offsets for v1/v2 hardware. `struct otpc_priv` stores device, mapped base, selected map, and active NVMEM config. Helper routines set commands, addresses, start bits, program data, and poll status. `bcm_otpc_nvmem_config` exposes read/write callbacks with 4-byte default stride/word size.

## Control flow
Probe selects OF/ACPI match data, maps registers, enables CPU access mode, resets the start bit, reads the `brcm,ocotp-size` property, adjusts size and v2 word size, and registers NVMEM. Reads issue one OTPC read command per row, poll command completion, copy row data registers, and reset the start bit. Writes validate alignment, perform the magic program-enable sequence, program rows, poll completion, and disable programming.

## Dependencies
The driver depends on MMIO, platform devices, OF or ACPI matching, delay/poll loops, and NVMEM provider APIs.

## Integration points
It binds to `brcm,ocotp`, `brcm,ocotp-v2`, `BRCM0700`, and `BRCM0701`. Consumers access the registered `bcm-ocotp` provider. The `brcm,ocotp-size` firmware property determines the exposed size.

## Risks
OTP writes are irreversible and the provider is not read-only. The write path returns early on program errors before disabling program mode in some failure cases inside the row loop. Global static `bcm_otpc_nvmem_config` is mutated per probe, which is common in simple drivers but can be risky with multiple instances. Alignment and row-size assumptions must match hardware.

## Test/build signals
Build signals require `CONFIG_NVMEM_BCM_OCOTP`. Runtime signals include successful size property parsing, NVMEM registration, correct v1/v2 word-size selection, read completion polling, and controlled write tests on noncritical OTP regions or hardware simulation.
