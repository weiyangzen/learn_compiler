# Research: sources/linux/drivers/char/ipmi/ipmi_dmi.h

## Purpose
Declares the optional DMI helper used by IPMI transport discovery to look up a slave address associated with an SI interface discovered through another mechanism.

## Important APIs/Data Structures
- Includes `ipmi_si.h` for `enum si_type`.
- Declares `ipmi_dmi_get_slave_addr(enum si_type si_type, unsigned int space, unsigned long base_addr)` under `#ifdef CONFIG_IPMI_DMI_DECODE`.

## Control Flow
This header does not implement control flow. Its role is to make `ipmi_dmi_get_slave_addr()` callable from other IPMI code only when DMI decode support is enabled.

## Dependencies
- `ipmi_si.h` for interface type definitions.
- The implementation in `ipmi_dmi.c`.

## Integration Points
- Used by code that prefers ACPI or other discovery sources but still needs a DMI-derived slave address.
- Keeps the DMI helper optional at compile time.

## Risks
- When `CONFIG_IPMI_DMI_DECODE` is disabled, consumers must compile without assuming the helper exists.
- The header is tiny, so any signature drift between declaration and implementation would be easy to miss but high impact.

## Test/Build Signals
- Build signal is simple: presence of the declaration when `CONFIG_IPMI_DMI_DECODE=y`.
- There are no runtime signals in this file itself.
