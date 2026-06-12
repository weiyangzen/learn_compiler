# Research: sources/linux/drivers/firmware/arm_scmi/vendors/imx/imx-sm-cpu.c

## Purpose
`imx-sm-cpu.c` implements the NXP i.MX SCMI CPU vendor protocol, exposing CPU start/stop, reset-vector programming, and started-state query operations.

## Important APIs/Data Structures
`enum scmi_imx_cpu_protocol_cmd` defines CPU attributes, start, stop, reset-vector-set, and info-get commands.

`struct scmi_imx_cpu_info` stores the discovered CPU count.

`struct scmi_imx_cpu_reset_vector_set_in` carries CPU ID, start/boot/resume flags, and 64-bit reset vector split into low/high words.

`struct scmi_imx_cpu_info_get_out` reports run mode, sleep mode, and reset vector.

`scmi_imx_cpu_proto_ops` exposes reset vector set, CPU start/stop, and CPU started query.

## Control Flow
Initialization gets protocol attributes, logs CPU count, then fetches and logs attributes for each CPU. Public operations validate CPU IDs against the discovered count before sending commands.

Start/stop selects `SCMI_IMX_CPU_START` or `SCMI_IMX_CPU_STOP`. Reset-vector set encodes selected flags and vector halves. Started-state query reads info and treats run modes START and SLEEP as started.

## Dependencies
The file depends on SCMI public APIs, `linux/scmi_imx_protocol.h`, SCMI `protocols.h`, module support, and kernel bit/endian helpers.

## Integration Points
The protocol registers as `SCMI_PROTOCOL_IMX_CPU` with NXP i.MX vendor/sub-vendor IDs. It is intended for i.MX CPU management consumers gated by the Kconfig dependency on `IMX_SCMI_CPU_DRV`.

## Risks
Initialization fails if any per-CPU attribute query fails, which makes a single bad descriptor fatal. `scmi_imx_cpu_attributes_get()` requests zero RX size while reading an output structure, relying on core max RX behavior. Run-mode interpretation is narrow and firmware-specific.

## Test/Build Signals
Build with `CONFIG_IMX_SCMI_CPU_EXT`. Runtime signals include version and CPU-count logs, per-CPU name logs, successful start/stop/reset-vector transfers, and correct started-state results for firmware run modes.
