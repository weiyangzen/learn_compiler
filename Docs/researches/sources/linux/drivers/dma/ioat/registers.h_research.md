# Research: sources/linux/drivers/dma/ioat/registers.h

## Purpose
`registers.h` is the MMIO and PCI register map for the IOAT driver. It defines controller-level, channel-level, DCA, interrupt, error, and latency-tolerance offsets plus the bit masks used throughout the runtime and probe code.

## Important APIs/Data Structures
- Controller register constants cover channel count, transfer capability, global interrupt control, device status, DMA capabilities, and prefetch limits.
- Channel register constants cover control, status, command, completion address, current descriptor address, DMA count, error reporting, and descriptor prefetch settings.
- Error masks such as `IOAT_CHANERR_HANDLE_MASK` and `IOAT_CHANERR_RECOVER_MASK` classify error bits for `dma.c` recovery logic.
- DCA and APIC-tag-map offsets define the register layout used by DCA-related setup.
- LTR and DRS constants support v3.4+ latency and descriptor prefetch configuration.

## Control Flow
- This file is declarative, but it governs virtually every IOAT MMIO path:
  - `init.c` reads capability/version/count registers and configures interrupts, LTR, and prefetch.
  - `dma.c` reads status/error/completion state, writes command and chain-address registers, and acknowledges/recovers failures.
  - `sysfs.c` validates interrupt coalescing against `IOAT_INTRDELAY_MASK`.

## Dependencies
- Included through `dma.h` and directly by IOAT implementation files.
- Coupled with hardware-generation checks from `hw.h`, since some offsets/macros are version-dependent (`IOAT_CHANCMD_OFFSET(ver)`, `IOAT_CHAINADDR_OFFSET(ver)`).

## Integration Points
- The macros are the low-level contract for all IOAT execution, probe, DCA, and sysfs code.
- Error masks directly influence how `ioat_eh()` distinguishes recoverable read/write faults from fatal programming errors.

## Risks
- Offset or mask mistakes here would break all IOAT MMIO access and are likely to fail at runtime in non-obvious ways.
- Version-dependent register address selection is centralized here; new hardware generations must extend these helpers carefully.
- Some constants encode policy assumptions, not just layout, such as the `IOAT_CHANCTRL_RUN` composite value and recoverable error masks.

## Test/Build Signals
- There are no tests in the file itself; validation comes from successful probe, correct interrupt operation, self-test execution, and stable error recovery behavior.
- Build success only confirms macro consumers still compile; it does not validate register correctness.
