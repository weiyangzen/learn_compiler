# Research: sources/linux/arch/powerpc/platforms/82xx/pq2.h

## Purpose
This header exposes common PQ2 restart support and PCI helpers to 82xx board files.

## Important APIs/Data Structures
It declares `pq2_restart()`, plus `pq2ads_pci_init_irq()` and `pq2_init_pci()` when PCI is enabled. When PCI is disabled it provides no-op inline stubs for the PCI helpers.

## Control Flow
There is no runtime flow in the header. The only conditional logic is compile-time selection between real PCI declarations and inline stubs.

## Dependencies
Depends on `pq2.c` for restart and on external PCI support code for the PCI helper declarations.

## Integration Points
Included by board files such as `ep8248e.c` and `km82xx.c` so they can reference the shared restart entry point and optional PCI support.

## Risks
The header advertises PCI helper APIs that are not implemented in this subset, so callers depend on broader platform linkage when PCI is enabled.

## Test/Build Signals
Compilation of board files with and without `CONFIG_PCI` is the main signal. There is no direct runtime behavior.
