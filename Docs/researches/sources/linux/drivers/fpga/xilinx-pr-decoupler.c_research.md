# Research: sources/linux/drivers/fpga/xilinx-pr-decoupler.c

## Purpose
This platform driver registers a Xilinx partial reconfiguration bridge for the PR Decoupler and DFX AXI Shutdown Manager IP blocks. It couples or decouples downstream logic through a control register.

## Important APIs/Data Structures
`struct xlnx_pr_decoupler_data` stores match configuration, MMIO base, and clock. `struct xlnx_config_data` supplies the user-visible bridge name for decoupler versus shutdown-manager variants. `xlnx_pr_decoupler_br_ops` implements `enable_set` and `enable_show`.

## Control Flow
Probe gets match data, maps the resource, acquires and prepares the `aclk`, and registers an FPGA bridge. Enabling the bridge writes `CTRL_CMD_COUPLE`; disabling writes `CTRL_CMD_DECOUPLE`. `enable_show()` reads the control register and reports enabled when the register is zero. Remove unregisters the bridge and unprepares the clock.

## Dependencies
The driver depends on platform resource mapping, clock framework calls, OF match data, and the FPGA bridge framework.

## Integration Points
It binds to `xlnx,pr-decoupler-*` and `xlnx,dfx-axi-shutdown-manager-*` compatible strings. FPGA regions can acquire this bridge and use it to isolate reconfigurable logic during programming.

## Risks
The bridge assumes a single control bit at offset zero. Clock enable failures directly block bridge operations. `enable_show()` returns negative errors or boolean-like state, so callers must handle both.

## Test/Build Signals
Build success requires FPGA bridge and clock APIs. Runtime signals are successful resource map, `aclk` prepare, bridge registration, and correct register readback after enable/disable operations.
