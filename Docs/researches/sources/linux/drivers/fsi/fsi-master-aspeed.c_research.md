# Research: sources/linux/drivers/fsi/fsi-master-aspeed.c

## Purpose
This platform driver implements an FSI master for the AST2600 OPB-attached FSI controller. It translates FSI master operations into OPB read/write transactions and registers the resulting master with the FSI core.

## Important APIs/Data Structures
`struct fsi_master_aspeed` embeds `struct fsi_master` and stores MMIO base, clock, lock, device, and optional CFAM reset GPIO. OPB register definitions cover trigger, address, data, status, IRQ mask/status, ordering, and retry controls. Master callbacks implement read, write, break, term, and link enable.

## Control Flow
Probe performs Tacoma cable mux fixup, maps registers, enables the clock, optionally sets up CFAM reset sysfs, configures OPB IRQ masks, address bases, byte ordering, retry counter, and OPB0 selection. It reads `FSI_MVER` to determine link count, initializes master registers, then calls `fsi_master_register()`. Read/write callbacks encode slave ID and link into the FSI address, run serialized OPB transfers, and reset master errors on `-EIO`.

## Dependencies
The driver depends on platform MMIO resources, clock framework, GPIO consumer APIs, OF matching, mutex serialization, polling helpers, trace events, and `fsi-master.h` register definitions.

## Integration Points
It binds to `aspeed,ast2600-fsi-master` and provides an FSI master to `fsi-core.c`. Optional GPIOs expose board-specific CFAM reset and cable routing behavior.

## Risks
OPB poll timeout is short and failures propagate as bus access errors. The code assumes OPB0 for all operations and notes future rework for OPB1/DMA. Cable fixup can alter bus divisor globally unless overridden by module parameter.

## Test/Build Signals
Runtime signals are successful clock enable, OPB version read, link count logging, master registration, CFAM discovery by the core, and successful OPB trace events without status error acknowledgments.
