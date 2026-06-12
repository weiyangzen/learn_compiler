# Research: sources/linux/drivers/fpga/socfpga.c

## Purpose
This platform FPGA manager supports Altera SoCFPGA configuration through FPGA manager control/status registers, a separate data register, and an interrupt-assisted CONF_DONE completion path.

## Important APIs/Data Structures
`struct socfpga_fpga_priv` holds base/data MMIO pointers, a completion, and IRQ number. `struct cfgmgr_mode` and `cfgmgr_modes[]` map MSEL strap values to control register CDRATIO and width bits. `socfpga_fpga_ops` implements manager `state`, `write_init`, `write`, and `write_complete`.

## Control Flow
Probe maps control and data resources, gets an IRQ, installs `socfpga_fpga_isr()`, and registers the manager. `write_init` rejects partial reconfiguration, resets the FPGA, waits for configuration phase, clears nSTATUS interrupt, and enables AXI config data transfer. `write` streams 32-bit chunks and trailing bytes to the data register. `write_complete` waits for CONF_DONE through completion/IRQ, disables data transfer, generates DCLKs, waits for user mode, and disables the manager.

## Dependencies
The file depends on platform MMIO resources, IRQs, completions, FPGA manager core, SoCFPGA register semantics, and MSEL strap values. It uses raw MMIO operations inside the ISR to avoid normal accessor overhead.

## Integration Points
It binds `altr,socfpga-fpga-mgr`, registers `Altera SOCFPGA FPGA Manager`, and participates in generic region programming. Device Tree must provide two MMIO resources and one IRQ.

## Risks
Polling timeouts are short and fixed in several state transitions. MSEL values outside the table fail configuration. The driver rejects partial reconfiguration. IRQ completion only treats CONF_DONE and nSTATUS high as success; failure modes are mostly reported as timeout.

## Test/Build Signals
Build signals include platform, IRQ, MMIO, and FPGA manager support. Runtime signals include correct state mapping in `/state`, successful reset-to-CFG transition, CONF_DONE interrupt completion, DCLK done status, and final USER_MODE status.
