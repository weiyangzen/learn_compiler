# Research: sources/linux/include/linux/tc.h

## Purpose
Defines the TURBOchannel bus, device, and driver interface along with firmware ROM offsets and architecture hooks.

## Important APIs/Data Structures
ROM offset constants identify firmware fields such as vendor, module, flags, and object tables. `struct tcinfo` captures PROM bus information. `struct tc_bus`, `struct tc_dev`, `struct tc_device_id`, and `struct tc_driver` model bus devices and drivers. Helpers include `to_tc_dev()`, `to_tc_driver()`, `tc_get_speed()`, `tc_register_driver()`, and `tc_unregister_driver()`.

## Control Flow
Architecture code supplies bus information, byte reads, and IRQ discovery. Drivers register a `tc_driver` with an ID table, match `tc_dev` instances, and use generic device-driver binding.

## Dependencies
The header depends on device core, resources, compiler helpers, I/O memory annotations, and architecture-provided TURBOchannel routines.

## Integration Points
MIPS/DEC platform code, the Linux driver model, device resources, and architecture PROM calls integrate through this header.

## Risks
The disabled `CONFIG_TC` registration stubs return success, which can hide absent bus support. ROM string sizes are fixed at eight characters plus terminator. Clock-speed math depends on valid PROM `clk_period`.

## Test/Build Signals
Build with and without `CONFIG_TC`. Platform tests should verify ROM parsing offsets, bus speed calculation, resource setup, IRQ discovery, and driver matching.
