# Research: sources/linux/drivers/fpga/zynq-fpga.c

## Purpose
This platform driver implements the FPGA manager for Xilinx Zynq PCAP/devcfg hardware. It configures PL through DMA into PCAP, handles full versus partial reconfiguration, and manages SLCR resets and level shifters.

## Important APIs/Data Structures
`struct zynq_fpga_priv` stores IRQ, clock, devcfg MMIO, SLCR regmap, DMA state, current scatterlist, spinlock, and completion. Register masks cover control, status, DMA, interrupts, resets, and level shifters. `zynq_fpga_ops` uses `write_sg`, not byte-buffer `write`.

## Control Flow
Probe maps devcfg registers, gets SLCR, IRQ, and clock, unlocks hardware, clears/masks interrupts, requests IRQ, and registers the manager. `write_init()` enables the clock, validates encrypted and full-bitstream preconditions, handles full-reconfig reset and PCFG_INIT sequence, enables PCAP, checks DMA queue state, and disables loopback. `write_sg()` validates alignment, DMA maps the SG table, queues DMA entries with `zynq_step_dma()`, waits for ISR completion, checks interrupt status, and unmaps. `write_complete()` waits for PCFG_DONE, releases PR control, and restores level shifters/resets for full reconfig.

## Dependencies
The driver depends on clocks, IRQs, DMA mapping, scatterlists, syscon regmap, MMIO polling, completions, and FPGA manager core.

## Integration Points
It binds to `xlnx,zynq-devcfg-1.0`. FPGA manager users provide SG-capable bitstreams; SLCR integration coordinates PS/PL isolation.

## Risks
DMA requires 64-bit aligned SG offsets and 4-byte lengths. Full reconfiguration rejects images without the byte-swapped sync word. Error recovery relies on hardware halting DMA after faults because no forced DMA cancel is available.

## Test/Build Signals
Build requires devcfg, regmap, DMA, and FPGA manager APIs. Runtime signals include IRQ registration, DMA completion interrupt, no IXR error flags, PCFG_DONE, and restored level shifters/resets.
