# Research: sources/linux/drivers/virt/coco/pkvm-guest/Kconfig

## Purpose
Defines the Arm pKVM protected guest driver option.

## Important APIs/Data Structures
`config ARM_PKVM_GUEST` is a bool prompt depending on `ARM64` and `DMA_RESTRICTED_POOL`.

## Control Flow
When selected, Kbuild builds the pKVM protected guest hypercall support.

## Dependencies
Requires Arm64 and restricted DMA pool support, matching the protected guest memory sharing model.

## Integration Points
Sourced by top-level CoCo Kconfig and consumed by the CoCo Makefile.

## Risks
As a bool, this support is built-in rather than modular. Missing DMA restricted pool support hides the option even on Arm64.

## Test/Build Signals
Configuration tests should verify visibility only for `ARM64 && DMA_RESTRICTED_POOL`.
