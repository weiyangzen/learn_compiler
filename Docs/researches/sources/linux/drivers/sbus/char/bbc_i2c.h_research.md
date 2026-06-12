# Research: sources/linux/drivers/sbus/char/bbc_i2c.h

## Purpose
Declares the shared BBC I2C bus, client, temperature, and fan-control structures plus the internal API between the BBC I2C controller and BBC environment-control implementation.

## Important APIs/Data Structures
`struct bbc_i2c_client` records bus, platform device, bus number, and address. `enum fan_action` defines fan policy decisions. `struct bbc_cpu_temperature` stores current, previous, and average CPU/ambient temperatures plus pending fan actions. `struct bbc_fan_control` stores fan state and speeds. `struct bbc_i2c_bus` owns MMIO pointers, waitqueue state, child device slots, and per-bus temperature/fan lists. Function declarations cover device lookup, client attach/detach, blocking register read/write, buffer read/write, and environment-control init/cleanup.

## Control Flow
The header itself has no runtime flow, but it defines the object relationships used during probe: `bbc_i2c.c` allocates a `bbc_i2c_bus`, child devices attach as `bbc_i2c_client`s, and `bbc_envctrl.c` links temperature and fan objects into both bus-local and global lists.

## Dependencies
Depends on Linux OF and list headers. The declared APIs assume platform devices, MMIO-backed I2C register access, and the companion BBC source files.

## Integration Points
This is the contract between `bbc_i2c.c` and `bbc_envctrl.c`. It is also the exported prototype source for low-level BBC I2C symbols that other in-kernel users could call.

## Risks
The header exposes blocking I2C operations without an explicit locking contract. `NUM_CHILDREN` is fixed at eight, so firmware nodes beyond that are ignored by the implementation. Fan and temperature arrays assume the BBC environment-control policy's two-channel CPU/ambient model.

## Test/Build Signals
Build signals are successful compilation of both BBC source files and no prototype mismatches for exported symbols. Runtime signals are validated indirectly through BBC I2C probe, environment-control attachment, and fan/temperature polling.
