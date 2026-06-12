# Research: sources/linux/include/linux/atm_tcp.h

## Purpose
This header declares the driver-specific kernel interface for the ATMTCP pseudo-device driver.

## Important APIs and Data Structures
It includes `uapi/linux/atm_tcp.h` for user-visible ATMTCP definitions. `struct atm_tcp_ops` contains callbacks to attach a VCC to an interface, create a persistent interface, remove a persistent interface, and track module ownership. The global `atm_tcp_ops` provides the registered callback table.

## Control Flow
Callers invoke operations through `atm_tcp_ops` to attach ATM VCCs or manage persistent ATMTCP interfaces. The concrete driver supplies callback behavior and module ownership.

## Dependencies
The file forward declares `struct atm_vcc` and `struct module`. It depends on ATM core types and the ATMTCP driver implementation to populate `atm_tcp_ops`.

## Integration Points
This header integrates ATMTCP driver-specific utilities, ATM VCC handling, and persistent pseudo-interface management.

## Risks
Global mutable operation tables require module lifetime handling via the `owner` field. Callers must check callback availability according to driver registration state. Interface numbers must be validated by the implementation.

## Test and Build Signals
Build signals include ATMTCP users resolving the global ops table. Runtime tests should cover attach, persistent interface create/remove, module unload safety, and failure behavior for invalid interface numbers.
