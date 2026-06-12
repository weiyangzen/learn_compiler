# Research: sources/linux/drivers/acpi/sbshc.h

## Purpose
Declares the public SMBus host-controller interface used by ACPI Smart Battery System code. This header is the contract between the concrete controller implementation in `sbshc.c` and external consumers.

## Important APIs/data structures
- Forward declaration `struct acpi_smb_hc`: keeps controller internals opaque to users.
- `enum acpi_smb_protocol`: enumerates supported SMBus transaction protocol encodings, including quick, byte, word, block, and process-call operations.
- `enum acpi_sbs_device_addr`: names the charger, manager, and battery slave addresses used by SBS logic.
- `typedef smbus_alarm_callback`: callback type for asynchronous alarm notifications.
- Function declarations:
  - `acpi_smbus_read()`
  - `acpi_smbus_write()`
  - `acpi_smbus_register_callback()`
  - `acpi_smbus_unregister_callback()`

## Control flow
- No executable logic exists in this header.
- Its main role is to define how higher-level SBS code invokes controller transactions and registers for alarm callbacks.

## Dependencies
- Relies on kernel integer typedefs like `u8`, provided indirectly by include order in consumers.
- Tied semantically to `sbshc.c`, which implements the opaque controller object and all declared functions.

## Integration points
- Consumers pass around `struct acpi_smb_hc *` without visibility into storage layout.
- The protocol constants must match the controller programming expected in `acpi_smbus_transaction()`.
- The device-address enum aligns with alarm filtering logic in `sbshc.c`.

## Risks
- The header depends on consumers including appropriate kernel type headers before it; by itself it does not include `<linux/types.h>`.
- Any mismatch between protocol encodings here and firmware/controller expectations would break all callers.
- Opaque type design prevents misuse of internal fields, but also means debugging often requires reading the implementation.

## Test/build signals
- Build signal: very small public header with no conditional compilation, so compile failures usually indicate missing type includes in consumers.
- Runtime signal: indirect only, through callers reaching the exported `sbshc.c` functions successfully.
