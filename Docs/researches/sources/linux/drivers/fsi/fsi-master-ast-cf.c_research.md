# Research: sources/linux/drivers/fsi/fsi-master-ast-cf.c

## Purpose
This platform driver implements an FSI master using the Aspeed AST2400/AST2500 ColdFire coprocessor. It offloads FSI bit-level protocol to firmware while Linux prepares commands, manages firmware memory, and registers a standard FSI master.

## Important APIs/Data Structures
`struct fsi_master_acf` embeds `struct fsi_master` and stores SCU regmap, GPIOs, reserved firmware memory, SRAM command/status area, optional CVIC, firmware flags, address cache, and link delays. It uses `struct fsi_msg` for protocol commands and the layout constants from `cf-fsi-fw.h`.

## Control Flow
Probe obtains SCU, GPIOs, reserved memory, optional AST2500 CVIC, and SRAM, installs GPIO coprocessor arbitration ops, initializes delays, then calls `fsi_master_acf_setup()`. Setup resets ColdFire, clears SRAM, grants GPIOs to the coprocessor, loads the matching firmware image, validates API version, configures memory maps and firmware header fields, starts ColdFire, waits for startup, and writes delay registers. FSI read/write/term/break callbacks build protocol commands, send them via SRAM command/status registers, parse coprocessor responses, handle busy/CRC retries, and update last-address compression state.

## Dependencies
The driver depends on CRC4, firmware loading, reserved memory, genalloc SRAM pools, Aspeed GPIO coprocessor APIs, syscon regmap, OF, optional CVIC mapping, and the FSI master ABI.

## Integration Points
It binds to `aspeed,ast2400-cf-fsi-master` and `aspeed,ast2500-cf-fsi-master`, loads `cf-fsi-fw.bin`, and registers one-link FSI master callbacks with `fsi-core.c`. The `external_mode` sysfs attribute switches GPIO ownership to an external master and triggers rescan.

## Risks
Firmware image signature, reserved-memory alignment, SRAM fixed offset, API version, and GPIO arbitration must all match hardware and firmware assumptions. Error paths must stop the coprocessor and release GPIOs correctly. External-mode transitions can invalidate active FSI topology.

## Test/Build Signals
Build requires Aspeed GPIO coprocessor and firmware support. Runtime signals include firmware load, API version log, `CF_STARTED`, successful command completions, FSI master registration, and CFAM discovery. Firmware missing or bad API version prevents probe.
