# Research: sources/linux/tools/testing/selftests/vfio/lib/drivers/ioat/registers.h

## Purpose
Defines IOAT PCI config and MMIO register offsets, bit masks, channel status values, command bits, and error flags used by the IOAT VFIO driver.

## Important APIs/Data Structures
Provides constants such as `IOAT_VER_OFFSET`, `IOAT_INTRCTRL_OFFSET`, `IOAT_CHANNEL_MMIO_SIZE`, `IOAT_CHANSTS_*`, `IOAT_CHANCMD_*`, chain-address offsets, error masks, and channel-control flags.

## Control Flow
No runtime flow. Driver code combines these constants with BAR/config accesses to reset, configure, start, and monitor IOAT DMA channels.

## Dependencies
Depends on the IOAT hardware register ABI and fixed integer/register-width semantics.

## Integration Points
Consumed by `ioat.c` to program IOAT channel state through VFIO-mapped BARs and PCI config space.

## Risks
Incorrect register offsets or status masks can hang or misprogram hardware. The header includes legacy/unused constants that may not be covered by current tests.

## Test/Build Signals
Compile-time inclusion by `ioat.c`; runtime validation comes from successful reset, DMA completion, and absence of channel errors.
