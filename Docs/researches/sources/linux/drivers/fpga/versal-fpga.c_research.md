# Research: sources/linux/drivers/fpga/versal-fpga.c

## Purpose
This platform driver registers a Xilinx Versal FPGA manager that loads a PDI by passing a coherent DMA buffer address to platform firmware.

## Important APIs/Data Structures
The driver has no private manager state. `versal_fpga_ops` implements a no-op `write_init` and a `write` callback. The write path allocates coherent memory, copies the image, calls `zynqmp_pm_load_pdi(PDI_SRC_DDR, dma_addr)`, and frees the buffer.

## Control Flow
Probe sets a 44-bit coherent DMA mask, then registers `Xilinx Versal FPGA Manager`. During programming, the FPGA manager core calls `write_init`, then `write`; firmware performs the actual load from DDR. The return value from `zynqmp_pm_load_pdi()` is propagated.

## Dependencies
The file depends on coherent DMA allocation, the FPGA manager framework, platform driver probing, OF matching, and `linux/firmware/xlnx-zynqmp.h` firmware interfaces.

## Integration Points
It binds to `xlnx,versal-fpga` and relies on Xilinx firmware services rather than direct configuration-port MMIO. It exposes standard FPGA manager behavior to kernel and userspace clients.

## Risks
The driver performs no image-size, format, or flag validation locally. Allocation copies the full image, so large PDIs require contiguous coherent memory. Correct operation depends on firmware availability and DMA mask support.

## Test/Build Signals
Build success requires the Xilinx firmware header and FPGA manager core. Runtime signals are successful DMA mask setup, manager registration, coherent allocation, and a zero firmware-load return code.
