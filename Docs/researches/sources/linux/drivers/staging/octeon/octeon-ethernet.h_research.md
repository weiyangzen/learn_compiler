# Research: sources/linux/drivers/staging/octeon/octeon-ethernet.h

## Purpose
Defines the shared external interface and per-netdev private state for the Octeon Ethernet driver.

## Important APIs/Data Structures
Includes real Octeon architecture headers under `CONFIG_CAVIUM_OCTEON_SOC` or local `octeon-stubs.h` for compile-test. `struct octeon_ethernet` stores port, queue, FAU counter base, netdev pointer, interface mode, PHY mode, TX free lists, link state, poll callback, delayed work, and OF node. The header declares cross-file driver functions and global module state.

## Control Flow
No executable flow. It controls which hardware abstraction source is visible to the rest of the driver and publishes function prototypes.

## Dependencies
Depends on OF and PHY headers, Octeon architecture CVMX headers on native builds, or the local stub definitions otherwise.

## Integration Points
Included by all Octeon Ethernet implementation files; it is the main cross-file ABI.

## Risks
The broad exposure of globals and private state makes cross-file coupling high. Stub/native type mismatches can hide compile-test gaps or produce behavior differences.

## Test/Build Signals
Native and compile-test builds should both compile all implementation files with consistent CVMX types and exported function prototypes.
