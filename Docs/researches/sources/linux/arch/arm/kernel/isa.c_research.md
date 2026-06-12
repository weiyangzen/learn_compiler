# Research: sources/linux/arch/arm/kernel/isa.c

## Purpose
Registers ARM ISA I/O translation parameters and exposes them through sysctl for legacy ISA-style port and memory access setups.

## Important APIs/Data Structures
Defines global ISA mapping parameters and exports `register_isa_ports(unsigned int membase, unsigned int portbase, unsigned int portshift)`. Uses a `ctl_table` array and `register_sysctl("bus/isa", ...)`.

## Control Flow
`register_isa_ports()` stores the caller-provided ISA memory base, port base, and port shift values, then publishes them under the `bus/isa` sysctl tree.

## Dependencies
Depends on generic sysctl registration and architecture-level ISA address globals.

## Integration Points
Allows board code to establish the ISA port-address translation contract that generic I/O helpers and debugging tools can inspect later.

## Risks
Incorrect base/shift configuration mis-translates all ISA I/O accesses. The file itself performs no validation.

## Test/Build Signals
A populated `bus/isa` sysctl tree with expected values is the observable runtime signal.
