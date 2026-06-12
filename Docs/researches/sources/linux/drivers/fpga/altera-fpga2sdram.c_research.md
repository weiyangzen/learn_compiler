# Research: sources/linux/drivers/fpga/altera-fpga2sdram.c

## Purpose
- Implements the Altera SoCFPGA FPGA-to-SDRAM bridge driver.
- Enables or disables preconfigured FPGA SDRAM access ports so FPGA reprogramming can be done safely when the new image preserves the same port layout.

## Important APIs/Data Structures
- `struct alt_fpga2sdram_data` stores the SDR controller regmap and handoff-derived port-reset mask.
- `altera_fpga2sdram_br_ops` exposes `enable_set` and `enable_show` to the FPGA bridge framework.
- Constants define the SDR controller FPGA port reset register and the system-manager handoff register used to recover port configuration.

## Control Flow
- Probe obtains `altr,sdr-ctl` and `altr,sys-mgr` syscon regmaps, reads the handoff mask, registers an FPGA bridge named `fpga2sdram`, and optionally applies the `bridge-enable` device-tree property.
- Enabling updates the SDR controller port-reset bits to the handoff mask; disabling clears those bits.
- `enable_show` reads the SDR controller register and reports whether all configured mask bits are enabled.
- Remove unregisters the FPGA bridge.

## Dependencies
- Depends on the FPGA bridge framework, regmap, syscon lookup by compatible string, platform/OF device matching, and SoCFPGA boot firmware handoff conventions.
- Requires the preloader or early firmware to have configured SDRAM port layout before Linux starts.

## Integration Points
- Used by FPGA region programming flows to quiesce FPGA-to-HPS SDRAM traffic around reconfiguration.
- Integrates with SoCFPGA device tree using `altr,socfpga-fpga2sdram-bridge`.

## Risks
- This driver cannot reconfigure port topology; it assumes the handoff mask matches both current and future bitstreams.
- Missing or stale syscon nodes prevent bridge registration.
- Enabling the bridge while the FPGA image expects different SDRAM ports can cause memory-access failures.

## Test/Build Signals
- Build requires `CONFIG_SOCFPGA_FPGA_BRIDGE` and the bridge framework.
- Runtime signals include bridge registration, the initialization log with handoff mask, and correct enable state changes in the SDR controller register.
