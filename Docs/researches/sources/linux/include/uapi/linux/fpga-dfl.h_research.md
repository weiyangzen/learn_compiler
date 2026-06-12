# Research: sources/linux/include/uapi/linux/fpga-dfl.h

## Purpose
This header defines the userspace ioctl ABI for FPGA devices using Intel-style Device Feature List infrastructure. It covers common API discovery, AFU port control, DMA mapping, interrupts, errors, and FME partial reconfiguration and port assignment.

## Important APIs/Data Structures
Common ioctls are `DFL_FPGA_GET_API_VERSION` and `DFL_FPGA_CHECK_EXTENSION`. Port APIs include `DFL_FPGA_PORT_RESET`, `GET_INFO`, `GET_REGION_INFO`, `DMA_MAP`, `DMA_UNMAP`, error IRQ controls, and user interrupt controls. FME APIs include `DFL_FPGA_FME_PORT_PR`, port release/assign, and error IRQ controls. Key structs are `dfl_fpga_port_info`, `dfl_fpga_port_region_info`, `dfl_fpga_port_dma_map`, `dfl_fpga_port_dma_unmap`, `dfl_fpga_irq_set`, and `dfl_fpga_fme_port_pr`.

## Control Flow
Userspace opens an FME or port device fd, discovers capabilities, maps AFU regions or DMA buffers, registers eventfds for interrupts, resets ports, or performs partial reconfiguration through ioctls.

## Dependencies
It includes `linux/types.h` and `linux/ioctl.h`. The ioctl ABI uses `argsz` and flags fields for extensibility.

## Integration Points
It integrates with DFL platform drivers, FPGA manager partial reconfiguration, eventfd-based interrupt notification, mmap regions, and IOMMU/DMA mapping.

## Risks
DMA mappings require page-aligned user memory and careful unmap lifetime handling. Partial reconfiguration can disrupt AFU activity. Flexible `evtfds[]` and `argsz` validation are critical for ABI safety.

## Test/Build Signals
Signals include DFL driver build coverage, ioctl ABI tests, DMA map/unmap tests, eventfd interrupt tests, and partial-reconfiguration error-path tests.
