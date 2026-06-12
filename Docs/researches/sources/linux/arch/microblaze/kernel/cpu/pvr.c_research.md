# Research: sources/linux/arch/microblaze/kernel/cpu/pvr.c

## Purpose
Provides raw access to MicroBlaze processor version registers and a small capability probe that decides whether PVR-backed CPU description is available.

## Important APIs/Data Structures
The key pieces are `cpu_has_pvr()`, `get_pvr(struct pvr_s *p)`, and the `get_single_pvr()` inline-assembly macro that emits `mfs ... rpvrN`.

## Control Flow
`cpu_has_pvr()` snapshots MSR flags, checks the PVR support bit, reads `rpvr0`, and then classifies the result. If the PVR support bit is absent it returns 0. If `PVR0_PVR_FULL_MASK` is set it returns 1, otherwise 2. `get_pvr()` then sequentially reads PVR words 0 through 11 into the caller-provided structure.

## Dependencies
Uses `asm/pvr.h`, `asm/exceptions.h`, and IRQ flag helpers for the MSR snapshot.

## Integration Points
`setup_cpuinfo()` uses `cpu_has_pvr()` to select the static vs PVR-enhanced path. KGDB caches a full `struct pvr_s` via `get_pvr()`.

## Risks
The function comment says `1: simple PVR` and `2: full PVR`, but the implementation and callers treat `1` as full-PVR support. That mismatch is a maintenance hazard even if the code path is internally consistent.

## Test/Build Signals
Runtime signal is the `pr_debug()` dump of `pvr0` and the boot path chosen by `setup_cpuinfo()`.
