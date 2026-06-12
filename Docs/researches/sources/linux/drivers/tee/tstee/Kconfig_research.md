# Research: sources/linux/drivers/tee/tstee/Kconfig

## Purpose

This Kconfig entry controls build selection for the Arm Trusted Services TEE driver. It exposes `CONFIG_ARM_TSTEE` as a tristate option for making Trusted Services FF-A Secure Partitions accessible through the Linux TEE userspace ABI.

## Important APIs/data structures

- `config ARM_TSTEE` is the only symbol in this file.
- The symbol depends on `ARM_FFA_TRANSPORT`.
- The help text documents the relationship between Trusted Services, FF-A Secure Partitions, and the TEE userspace interface.

## Control flow

Kconfig evaluation only offers the option when FF-A transport support is enabled. If selected as built-in or module, the Makefile builds the TSTEE driver object.

## Dependencies

The direct dependency is `ARM_FFA_TRANSPORT`. The driver also relies at source level on generic TEE core support, but that relationship is expressed by the source includes and broader TEE build context rather than an explicit dependency in this file.

## Integration points

`drivers/tee/tstee/Makefile` consumes `CONFIG_ARM_TSTEE`. The compiled driver registers as an FF-A driver and then publishes a generic TEE device.

## Risks

The Kconfig symbol does not explicitly depend on `TEE`; if the parent TEE Kconfig/Makefile structure does not guarantee TEE core availability, configuration dependencies should be reviewed. As a module, users need compatible FF-A firmware exposing the Trusted Services RPC protocol UUID.

## Test/build signals

Build tests should cover `CONFIG_ARM_TSTEE=y`, `m`, and unset with `ARM_FFA_TRANSPORT` enabled. Menu visibility should disappear when FF-A transport is unavailable. Runtime readiness is indicated by successful FF-A device match and TEE device registration from `core.c`.
