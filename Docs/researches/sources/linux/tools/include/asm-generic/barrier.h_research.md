# Research: sources/linux/tools/include/asm-generic/barrier.h

## Purpose

`barrier.h` supplies generic memory barrier definitions for tools builds when an architecture has not provided stronger versions.

## Important APIs and Data Structures

- `mb()` defaults to the compiler `barrier()` macro.
- `rmb()` defaults to `mb()`.
- `wmb()` defaults to `mb()`.

## Control Flow

The header conditionally defines fallback macros only outside assembly and only when the macros were not already defined by an architecture-specific header.

## Dependencies

It depends on `<linux/compiler.h>` for `barrier()` and on includers providing any architecture-specific overrides first if needed.

## Integration Points

Tools code including Linux-like headers can use `mb`, `rmb`, and `wmb` with a generic fallback, while architectures can override them with CPU-ordering barriers.

## Risks

The fallback is only a compiler barrier, not a hardware memory barrier. That is insufficient for device or SMP ordering on weakly ordered architectures unless an architecture override is supplied.

## Test and Build Signals

Compile success verifies barrier macros are defined. Runtime validation is architecture-dependent; on weakly ordered targets, tests involving device rings or shared memory should confirm stronger barriers are selected elsewhere.
