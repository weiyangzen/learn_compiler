# Research: sources/linux/drivers/firmware/efi/libstub/systable.c

## Purpose

This file provides the default global EFI system table pointer for libstub builds that need a standalone definition.

## Important APIs/Data Structures

- Defines `const efi_system_table_t *efi_system_table`.
- The symbol is the root object used by `efi_bs_call`, `efi_rt_call`, table attribute access, console output, and many protocol lookups.

## Control Flow

There is no runtime logic. Architecture entry code or zboot setup stores the firmware-provided system table pointer into this global before helpers use it.

## Dependencies

It depends on EFI type definitions and architecture EFI headers.

## Integration Points

All common stub helpers integrate through this symbol unless an architecture provides its own definition. x86 defines its own `efi_system_table` in `x86-stub.c`, so build selection determines which definition is linked.

## Risks

The main risk is multiple-definition or missing-definition linkage when build rules include the wrong object. At runtime, using helpers before initializing this pointer can fault immediately.

## Test/Build Signals

Build signals are clean EFI stub links for architectures using this object. Runtime signal is basic firmware service access, such as logging or protocol lookup, working from the first entry point onward.
