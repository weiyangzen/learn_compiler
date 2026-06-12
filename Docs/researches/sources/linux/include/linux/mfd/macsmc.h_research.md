# Research: sources/linux/include/linux/mfd/macsmc.h

## Purpose
This header defines the core public interface for Apple SMC access on Apple Silicon systems. It standardizes SMC key representation, key metadata, boot state, core device state, synchronous and atomic read/write operations, key lookup helpers, typed accessors, and event notification storage.

## Important APIs/Data Structures
`smc_key` is a `u32` FourCC key type. `SMC_KEY()`, `_SMC_KEY()`, and `__SMC_KEY()` convert source-level key names or characters into the natural integer order expected by SMC firmware. Key flags define readable, writable, and function-key properties.

`struct apple_smc_key_info` reports a key's type code, payload size, and flags. `enum apple_smc_boot_stage` tracks boot, initialized, no-shared-memory error, and crash states. `struct apple_smc` contains device identity, key range/cache metadata, notifier chain, RTKit handle, boot completion, SRAM/shared-memory state, command sequencing, atomic-mode state, command completion, mutex, and spinlock.

The exported API includes `apple_smc_read()`, `apple_smc_write()`, `apple_smc_rw()`, key-by-index lookup, key-info lookup, atomic-mode entry, and atomic writes. `APPLE_SMC_TYPE_OPS()` generates typed read/write/rw helpers for signed and unsigned 8/16/32/64-bit values. Flag helpers convert boolean state through `u8`.

## Control Flow
SMC clients wait for the core to initialize, then use key metadata or direct key access to read and write firmware-backed values. Normal operations serialize through the mutex and completion path. Shutdown/reboot paths can enter atomic mode, after which only atomic writes are valid and the spinlock/atomic fields coordinate non-sleeping command completion.

## Dependencies
The header depends on Apple RTKit structures, Linux device/resource/completion/mutex/spinlock/notifier concepts, and the backend implementation that sends commands through mailbox or shared memory.

## Integration Points
Integration points include Apple platform thermal, power, reboot/shutdown, sensor, keyboard/backlight, and other SMC-key consumers. The blocking notifier chain is the event fanout point for messages received from firmware.

## Risks
SMC key byte order is part of the ABI; constructing keys outside the macros can silently address the wrong firmware key. Typed read helpers require an exact returned byte count and convert short reads to `-EINVAL`. Atomic mode intentionally disables the normal API surface, so clients must not mix normal and atomic SMC calls after entering it. Shared-memory initialization and SMC crash boot stages need careful error handling by consumers.

## Test/Build Signals
Build signals include consumers compiling against the typed inline helpers and RTKit-backed core definitions. Runtime signals include valid key count/first/last discovery, successful key-info lookup, correct typed read sizes, notifier delivery for SMC events, and successful atomic write during shutdown or reboot paths.
