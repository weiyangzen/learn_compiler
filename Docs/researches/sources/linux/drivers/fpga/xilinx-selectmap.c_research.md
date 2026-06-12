# Research: sources/linux/drivers/fpga/xilinx-selectmap.c

## Purpose
This platform transport driver loads Xilinx Spartan-7 and 7 Series FPGA firmware over SelectMAP while reusing the common Xilinx FPGA manager core.

## Important APIs/Data Structures
`struct xilinx_selectmap_conf` embeds `struct xilinx_fpga_core` and stores the SelectMAP MMIO base. `xilinx_selectmap_write()` writes each byte of the configuration stream to the mapped data register. Optional `csi` and `rdwr` GPIOs are configured high for active-low signals.

## Control Flow
Probe allocates the configuration object, initializes the core device and write callback, maps the SelectMAP resource, requests optional CSI_B and RDWR_B GPIOs, then calls `xilinx_core_probe()`. Programming flow thereafter is owned by `xilinx-core.c`, which invokes the SelectMAP write callback for data and completion padding.

## Dependencies
The driver depends on platform MMIO mapping, GPIO consumer APIs, OF matching, and the local Xilinx core header.

## Integration Points
It binds to `xlnx,fpga-xc7s-selectmap`, `xlnx,fpga-xc7a-selectmap`, `xlnx,fpga-xc7k-selectmap`, and `xlnx,fpga-xc7v-selectmap`. It provides the transport layer beneath the standard FPGA manager interface.

## Risks
The write loop does not poll a ready/busy signal, so platform timing must tolerate continuous byte writes. Optional GPIO absence is accepted, which shifts responsibility to board wiring or external setup.

## Test/Build Signals
Build success requires `xilinx_core_probe()`. Runtime signals include successful resource mapping, optional GPIO setup, core manager registration, and DONE completion handled by the shared core.
