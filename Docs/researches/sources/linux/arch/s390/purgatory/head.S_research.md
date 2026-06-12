# Research: sources/linux/arch/s390/purgatory/head.S

## Purpose
Implements the s390 purgatory entry code that runs between the old and new kernels, verifies the
SHA-256 digest, optionally returns to the old kernel, and relocates crash-kernel memory when needed.

## Important APIs/Data Structures
Important items are the macros `MEMCPY`, `MEMSWAP`, and `START_NEXT_KERNEL`, the entry symbol
`purgatory_start`, and the data symbols such as `purgatory_sha256_digest`, `purgatory_sha_regions`,
`kernel_entry`, `kernel_type`, `crash_start`, and `crash_size`.

## Control Flow
Execution begins by forcing the CPU back into a known architecture and addressing mode, saving
registers, setting up a local stack, and calling `verify_sha256_digest`. For normal kexec it jumps
directly to the next kernel when the digest matches; for crash kernels it may first return after
verification-only invocation, otherwise it copies itself to a safe destination, swaps crash memory
around the destination image, and then starts the crash kernel with `diag 0x308`.

## Dependencies
Depends on the purgatory C digest checker, the linker-provided data layout, and low-level s390
instructions for SIGP, DIAG, PSW load, and move-string operations. It also relies on the structure
layout constants from the included headers.

## Integration Points
This file is the operational heart of the s390 purgatory image. The rest of the purgatory build
exists to package data and helper code around this assembly entry path so the kernel can safely
transition into a new image.

## Risks
Risks are high because the code self-relocates and mutates crash-memory contents while already past
the normal kernel environment. Stack sizing, buffer overlap, register preservation, and the two-
phase crash-kernel invocation contract are all easy places to introduce catastrophic handoff
failures.

## Test/Build Signals
Build signals are the explicit `ENTRY(purgatory_start)` linkage and the aligned section layout
expected by the linker script. Runtime validation only happens during kexec and crash-kernel
execution, not through ordinary unit tests.
