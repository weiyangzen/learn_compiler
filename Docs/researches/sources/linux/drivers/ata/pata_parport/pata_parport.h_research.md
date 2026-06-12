# Research: sources/linux/drivers/ata/pata_parport/pata_parport.h
## Purpose
This header defines the contract between the `pata_parport` core and each protocol backend. It packages the shared adapter state, the callback table for protocol modules, and the low-level port-I/O helper macros that most backends use directly.

## Important APIs/Data Structures
`struct pi_adapter` carries the device object, selected protocol, parport base, mode, delay, unit number, saved register values, protocol-private state, and `struct pardevice *`. `struct pi_protocol` defines the callback surface for register accesses, block transfers, connect/disconnect, probe logic, and optional init/release hooks, while `module_pata_parport_driver()` is the convenience macro for one-protocol modules.

## Control Flow
The header itself has no runtime control flow, but it shapes all runtime behavior by defining which callbacks the core may call and which fields a backend may update. The low-level helpers such as `w0()`, `r1()`, `w4w()`, and `r4l()` also assume a local `pi` pointer and enforce the delay policy through `delay_p`.

## Dependencies
The file depends on libata types, the generic device model, and low-level x86-style port I/O helpers such as `inb()` and `outb()`. All protocol backends and the core source file include it, so it sits at the center of the subsystem's compile-time dependency graph.

## Integration Points
Every protocol `.c` file in the directory instantiates a `struct pi_protocol` defined here, and the core consumes that structure through the exported registration functions. The `PATA_PARPORT_SHT` macro also couples protocol drivers to libata's `ATA_PIO_SHT` template shape.

## Risks
The helper macros are convenient but brittle because they depend on lexical naming conventions and directly perform hardware I/O with side effects. Any field or callback contract change in this header propagates across all protocol backends and the core at once, making it one of the highest-leverage files in the subsystem.

## Test/Build Signals
The clearest build signal is that every protocol backend should compile cleanly against this interface. At runtime, correct behavior is reflected indirectly: registration, probing, and block-transfer callbacks all work only if this header's contract remains aligned with both the core and backend implementations.
