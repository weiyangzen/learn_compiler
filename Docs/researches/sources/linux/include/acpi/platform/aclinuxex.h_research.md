# Research: sources/linux/include/acpi/platform/aclinuxex.h

## Purpose
Adds Linux-specific ACPICA OS-layer implementations and macros that need Linux kernel facilities after the base Linux ACPICA environment has been established.

## Important APIs/Data Structures
Defines 64-bit divide/shift fallback macros when native divide is absent, prototypes for `acpi_os_initialize()` and `acpi_os_terminate()`, allocation macros using `kmalloc`/`kzalloc`, object cache allocation, lock creation/deletion helpers, raw-lock acquire/release, thread ID mapping, and debugger stubs.

## Control Flow
Kernel-only preprocessor branches expose these helpers. Allocation macros choose `GFP_ATOMIC` when interrupts are disabled and `GFP_KERNEL` otherwise. Lock creation allocates and initializes Linux spinlock objects, returning ACPICA status codes.

## Dependencies
Requires Linux kernel allocation, current-task, interrupt-state, spinlock, raw-spinlock, and `do_div` facilities already included by `aclinux.h`.

## Integration Points
Used by ACPICA OS services in the Linux kernel for allocation, cache allocation, spinlocks, raw locks, debugger setup, and thread identity.

## Risks
Allocation context is critical during resume and interrupt-disabled paths. Lock lifetime must match ACPICA expectations, and raw-lock flags must be restored exactly.

## Test/Build Signals
Kernel ACPI builds exercise these macros. Runtime signals include successful ACPICA initialization, no sleep-in-atomic allocation warnings, and no lockdep false positives for ACPICA-created locks.
