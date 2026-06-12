# Research: sources/linux/drivers/fpga/ts73xx-fpga.c

## Purpose
This platform driver registers an FPGA manager for Technologic Systems TS-73xx boards with an onboard Altera Cyclone II FPGA. It implements byte-at-a-time programming through two memory-mapped registers.

## Important APIs/Data Structures
`struct ts73xx_fpga_priv` stores the mapped I/O base and device. Register constants define data/config offsets and bits for reset, write-ready, load-ok, and config-load strobes. `ts73xx_fpga_ops` provides `write_init`, `write`, and `write_complete` callbacks for the FPGA manager core.

## Control Flow
Probe maps the single platform resource and calls `devm_fpga_mgr_register()`. Programming starts by driving reset low/high with microsecond delays. The write callback polls `TS73XX_FPGA_WRITE_DONE` before writing each byte to the data register. Completion toggles `TS73XX_FPGA_CONFIG_LOAD`, then requires `TS73XX_FPGA_LOAD_OK` or returns `-ETIMEDOUT`.

## Dependencies
The driver depends on platform-device resource mapping, MMIO byte accessors, `readb_poll_timeout()`, delay helpers, and the FPGA manager framework.

## Integration Points
It integrates as platform driver `ts73xx-fpga-mgr`; board code or device registration must provide the memory resource. Userspace reaches it through standard FPGA manager interfaces.

## Risks
Programming is synchronous and byte-oriented, so long images can tie up the caller. The driver has no bitstream validation, no partial reconfiguration flag handling, and no explicit device-tree match table in this file.

## Test/Build Signals
Build success requires FPGA manager core and platform MMIO support. Runtime signals are successful manager registration, no poll timeout during writes, and `LOAD_OK` observed during completion.
