# Research: sources/linux/include/linux/stm.h

## Purpose
This header defines the System Trace Module class interfaces for registering STM devices, registering trace sources, and writing STP packets.

## Important APIs/Data Structures
Important enums are `stp_packet_type`, `stp_packet_flags`, and `stm_source_type`. Key structures are `stm_data` and `stm_source_data`. APIs include `stm_register_device()`, `stm_unregister_device()`, `stm_source_register_device()`, `stm_source_unregister_device()`, and `stm_source_write()`.

## Control Flow
An STM hardware driver fills `stm_data` callbacks and registers the device. A source driver fills `stm_source_data` and registers as a producer. When a source is linked to an STM device, source writes flow through STM policy/channel allocation and call the device `packet()` callback to emit STP packets.

## Dependencies
It depends on the device model, module ownership, physical addresses, ssize/size types, and STM class internals represented by opaque `stm_device` and `stm_source_device` pointers.

## Integration Points
The header connects STM hardware drivers, ftrace/user trace sources, channel policy, mmap-capable trace windows, and module registration.

## Risks
Risks include device `packet()` callbacks returning invalid byte counts, unsupported packet type/flag combinations, channel/master conflicts, and failing to quiesce hardware in `unlink()`.

## Test/Build Signals
Signals include STM device/source registration tests, ftrace STM source writes, packet callback return-value tests, mmap address behavior when provided, and link/unlink lifecycle coverage.
