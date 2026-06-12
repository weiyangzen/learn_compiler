# Research: sources/linux/drivers/fpga/xilinx-core.c

## Purpose
This file provides common FPGA manager logic for Xilinx Spartan-6 and 7 Series slave-configuration transports. Transport drivers supply a byte-stream `write` callback while this core handles PROGRAM_B, INIT_B, DONE sequencing, and manager registration.

## Important APIs/Data Structures
`struct xilinx_fpga_core` is defined in the companion header and stores device, transport write callback, and GPIO descriptors. `xilinx_core_ops` provides manager `state`, `write_init`, `write`, and `write_complete`. `xilinx_core_probe()` is exported for transport drivers.

## Control Flow
Probe validates core inputs, gets PROGRAM_B, optional INIT_B, and DONE GPIOs, then registers an FPGA manager. `write_init()` rejects partial reconfiguration, pulses PROGRAM_B, waits for INIT_B assertion/deassertion or fallback delays, verifies DONE is low, then waits for programming latency. `write()` delegates to the transport. `write_complete()` repeatedly clocks `0xff` padding via the transport until DONE or timeout, then reports likely INIT_B-derived failure causes.

## Dependencies
The core depends on GPIO consumer APIs, OF compatibility for legacy GPIO names, jiffies/time helpers, delays, and the FPGA manager framework.

## Integration Points
`xilinx-spi.c` and `xilinx-selectmap.c` call `xilinx_core_probe()` after installing their transport callbacks. Userspace sees one FPGA manager regardless of transport.

## Risks
DONE high at init and INIT_B timeout are hard failures. Partial reconfiguration is intentionally unsupported. If INIT_B is absent, diagnosis is weaker and relies on fixed delays. Completion depends on transport writes continuing to clock configuration.

## Test/Build Signals
Build requires the exported symbol to match the header. Runtime signals include GPIO acquisition, manager registration, successful INIT_B transitions, clean transport writes, and DONE observed before `config_complete_timeout_us`.
