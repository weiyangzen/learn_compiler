# Research: sources/linux/drivers/firmware/imx/sm-cpu.c

## Purpose
Wraps the i.MX SCMI CPU protocol and exports simple CPU management helpers to other kernel code.

## Important APIs/data structures
Global `imx_cpu_ops` and protocol handle `ph` back exported helpers `scmi_imx_cpu_reset_vector_set()`, `scmi_imx_cpu_start()`, and `scmi_imx_cpu_started()`.

## Control flow
SCMI probe obtains protocol operations for `SCMI_PROTOCOL_IMX_CPU`. Exported helpers return `-EPROBE_DEFER` until probe succeeds and then delegate to protocol ops.

## Dependencies
Uses SCMI core, `linux/scmi_imx_protocol.h`, module SCMI driver registration, and i.MX SM public header.

## Integration points
Registers an SCMI driver named `scmi-imx-cpu` and exports CPU control services for platform clients.

## Risks
Only one global protocol instance is supported. Callers must handle `-EPROBE_DEFER` and validate output pointers.

## Test/build signals
Built by `CONFIG_IMX_SCMI_CPU_DRV` if the Makefile rule expands correctly. Runtime signal is successful SCMI device probe for protocol `SCMI_PROTOCOL_IMX_CPU`.
