# Research: sources/linux/drivers/firmware/efi/vars.c

## Purpose
Provides the central registration, locking, and wrapper layer for EFI variable backends.

## Important APIs/data structures
Global `__efivars` points to the active backend and `efivars_lock` serializes access. Exports include `efivar_is_available()`, `efivars_register()`, `efivars_unregister()`, `efivar_supports_writes()`, lock helpers, variable get/next/set wrappers, and `efivar_query_variable_info()`.

## Control flow
Backends register a single `struct efivars` plus operations. Registration announces read-only or read-write capability through `efivar_ops_nh`. Set operations optionally query variable-store limits before selecting blocking or nonblocking backend setters.

## Dependencies
Uses EFI types and `struct efivar_operations`, Linux semaphores, notifier chains, module exports, UCS-2 sizing, and size constants.

## Integration points
Consumed by efivarfs, EFI pstore, boot variable helpers, GSMI, TEE STMM, and generic EFI runtime variable implementations.

## Risks
Only one backend can be registered. Many wrappers assume the caller holds `efivars_lock`, so misuse can race backend unregister or violate firmware serialization expectations.

## Test/build signals
Build is core EFI variable infrastructure. Runtime signals include registration logs, notifier events, efivarfs access, and variable set rejection when store limits fail.
