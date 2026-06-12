# Research: sources/linux/drivers/fpga/lattice-sysconfig.c

## Purpose
This file implements transport-independent Lattice sysCONFIG FPGA manager logic. It sequences refresh, ISC enable/erase/init, address initialization, burst bitstream writing, completion, status polling, and cleanup using callbacks supplied by a transport such as SPI.

## Important APIs/Data Structures
The central input is `struct sysconfig_priv` from `lattice-sysconfig.h`, including optional PROGRAM/INIT/DONE GPIOs and four transfer callbacks. `sysconfig_fpga_mgr_ops` implements manager `state`, `write_init`, `write`, and `write_complete`. Helper commands include ISC enable/disable/erase, LSC refresh, status read, busy check, init address, and burst write.

## Control Flow
`sysconfig_probe()` validates callbacks, obtains optional GPIOs, stores them in private data, and registers the FPGA manager. `write_init` rejects partial reconfiguration, enters program mode via GPIO refresh or LSC refresh, enters ISC mode with erase, initializes the address shift register, and starts burst write. `write` streams data through the burst callback. `write_complete` completes the burst, waits for not-busy, checks DONE/status or DONE GPIO, disables ISC, and runs cleanup on failure.

## Dependencies
The file depends on FPGA manager core, GPIO descriptors, delay/poll helpers, and transport callbacks. It requires command semantics defined in the local sysCONFIG header and optional board GPIO wiring.

## Integration Points
`lattice-sysconfig-spi.c` provides SPI callbacks and calls `sysconfig_probe()`. Additional transports can reuse this file by filling the same callback interface. The registered manager participates in the generic FPGA region/manager programming flow.

## Risks
Partial reconfiguration is explicitly unsupported. When GPIOs are absent, the driver relies entirely on LSC status bits; status command failures can make state unknown. Cleanup erases and refreshes after failed completion, which may destroy partial programming state by design.

## Test/Build Signals
Build signals include successful export of `sysconfig_probe()` and manager registration from a transport driver. Runtime signals include optional GPIO polling, successful busy/status polling, absence of `SYSCONFIG_STATUS_FAIL/ERR`, and DONE asserted after completion.
