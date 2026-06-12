# Research: sources/linux/drivers/fpga/altera-hps2fpga.c

## Purpose
- Implements Altera SoCFPGA HPS-to-FPGA, lightweight HPS-to-FPGA, and FPGA-to-HPS bridge drivers.
- Controls bridge reset and, for HPS-to-FPGA paths, L3 remap visibility.

## Important APIs/Data Structures
- `struct altera_hps2fpga_data` stores bridge name, reset control, optional L3 regmap/remap mask, and clock handle.
- Static bridge templates describe `hps2fpga`, `lwhps2fpga`, and `fpga2hps`.
- `altera_hps2fpga_br_ops` exposes bridge enable/disable operations.
- `l3_remap_shadow` and `l3_remap_lock` protect writes to the write-only L3 remap register.

## Control Flow
- Probe selects bridge data from OF match data, obtains reset control, optional `altr,l3regs` syscon, and clock, then enables the clock.
- Optional `bridge-enable` applies an initial reset/remap state before bridge registration.
- Enabling deasserts reset and sets remap bits when needed; disabling asserts reset and clears remap bits.
- Remove unregisters the bridge and disables the clock.

## Dependencies
- Depends on reset-controller APIs, clocks, regmap/syscon, OF match data, platform devices, spinlocks, and FPGA bridge core.
- Requires SoCFPGA-compatible device-tree nodes and reset/clock resources.

## Integration Points
- Bridges are used by FPGA regions and userspace bridge control to isolate host/fabric traffic around reconfiguration.
- L3 remap handling makes HPS-to-FPGA bridges visible or hidden to L3 masters in addition to reset control.

## Risks
- The static match-data structures are mutated with device-specific resources, so multiple instances of the same compatible could share state unexpectedly.
- L3 remap is write-only and depends on a software shadow; any missed writer can desynchronize hardware and cached state.
- Reset status is returned directly as enable state, so polarity interpretation must match reset-controller behavior.

## Test/Build Signals
- Build requires `CONFIG_SOCFPGA_FPGA_BRIDGE`.
- Runtime signals include successful reset, clock, and syscon acquisition plus visible bridge state changes and correct L3 remap behavior for HPS-to-FPGA variants.
