# Research: sources/linux/tools/testing/selftests/vfio/lib/drivers/dsa/registers.h

## Purpose
Defines Intel IDXD/DSA register offsets, bitfields, capability structures, command/status constants, work-queue/group configuration layouts, performance/event log structures, and descriptor-related constants used by the DSA VFIO driver.

## Important APIs/Data Structures
Provides PCI IDs, `union gen_cap_reg`, `wq_cap_reg`, `group_cap_reg`, `engine_cap_reg`, `offsets_reg`, command/status enums, `union sw_err_reg`, `struct grpcfg`, `union wqcfg`, offset macros, DSA capability unions, and many IDXD register constants.

## Control Flow
This header has no runtime flow. It supplies typed overlays and macros that driver code uses to read/write MMIO and configuration tables.

## Dependencies
Depends on `linux/idxd.h` or UAPI idxd definitions and kernel-style integer/bitfield assumptions.

## Integration Points
Consumed by `dsa.c` to configure DSA hardware and decode errors. It mirrors kernel/hardware register contracts for selftest-only device programming.

## Risks
Large hardware register headers are prone to drift from upstream definitions. Bitfield layout is compiler/ABI sensitive. Incorrect constants can misprogram real hardware during VFIO tests.

## Test/Build Signals
Compile-time validation occurs through `dsa.c`; runtime validation appears as successful DSA command execution and absence of SWERR reports.
