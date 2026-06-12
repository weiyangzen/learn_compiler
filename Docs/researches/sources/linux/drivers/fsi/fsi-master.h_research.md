# Research: sources/linux/drivers/fsi/fsi-master.h

## Purpose
This header defines the ABI between FSI master implementations and the FSI core, plus common register and protocol constants used by hardware and software masters.

## Important APIs/Data Structures
`struct fsi_master` embeds a `struct device`, index, link count, flags, scan mutex, and callback pointers for read, write, TERM, break, link enable, and link configuration. The header also defines master control registers, reset/error bits, hub link window sizes, FSI protocol delays, retry limits, command opcodes, response tags, CRC size, and `FSI_MASTER_FLAG_SWCLOCK`.

## Control Flow
Master drivers populate `struct fsi_master` and call `fsi_master_register()`. The core invokes callbacks during link scanning, slave initialization, error handling, and client read/write operations. `fsi_master_unregister()` tears down scanned topology and device state.

## Dependencies
The header depends on Linux device and mutex types. Its constants are consumed by FSI core, GPIO/ColdFire masters, Aspeed master, and hub master.

## Integration Points
All listed FSI master drivers include this header. It is the primary integration contract for the FSI subsystem and documents lifetime ownership expectations around master registration and release callbacks.

## Risks
Master implementations must honor callback size/alignment expectations enforced by the core and must manage device lifetime carefully because registration/unregistration owns references. Incorrect `n_links`, flags, or callbacks can break scanning or error recovery.

## Test/Build Signals
Build signals are successful compilation of all master drivers against this ABI. Runtime signals are master registration, scanned links, and callbacks operating correctly under core retry/error-handling paths.
