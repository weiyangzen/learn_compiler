# Research: sources/linux/drivers/fpga/zynqmp-fpga.c

## Purpose
This platform driver registers an FPGA manager for Xilinx ZynqMP PCAP programming through platform firmware. It supports partial reconfiguration by translating manager flags into firmware flags.

## Important APIs/Data Structures
`struct zynqmp_fpga_priv` stores the device and the current image flags captured during `write_init`. `IXR_FPGA_DONE_MASK` interprets firmware status for manager state. A read-only `status` sysfs attribute exposes `zynqmp_pm_fpga_get_config_status()`.

## Control Flow
Probe allocates private data and registers the FPGA manager with sysfs attribute groups. `write_init()` records `info->flags`. `write()` allocates coherent DMA memory, copies the bitstream, issues a write memory barrier, sets `XILINX_ZYNQMP_PM_FPGA_PARTIAL` when requested, calls `zynqmp_pm_fpga_load()`, and frees the DMA buffer. `state()` queries firmware FPGA status and returns OPERATING when DONE is set.

## Dependencies
The driver depends on coherent DMA allocation, FPGA manager core, OF platform probing, and `linux/firmware/xlnx-zynqmp.h` firmware calls.

## Integration Points
It binds to `xlnx,zynqmp-pcap-fpga` and exposes a standard FPGA manager plus a ZynqMP-specific `status` attribute.

## Risks
It does not validate bitstream format locally. Programming requires enough coherent DMA memory for the full image and reliable firmware service availability. Flags are stored per manager instance, so programming must follow manager-core serialization.

## Test/Build Signals
Build success requires Xilinx firmware interfaces. Runtime signals are successful manager registration, DMA allocation, zero firmware load return, DONE from `zynqmp_pm_fpga_get_status()`, and readable config status.
