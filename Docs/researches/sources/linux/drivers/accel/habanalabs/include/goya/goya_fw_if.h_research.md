# Research: sources/linux/drivers/accel/habanalabs/include/goya/goya_fw_if.h

## Purpose
Supplies a small firmware-interface constant set for Goya: event queue MSI-X routing, CPU boot address, firmware placement offsets, and a low PLL frequency reference.

## Important APIs/Data Structures
- `GOYA_EVENT_QUEUE_MSIX_IDX` fixes the MSI-X vector index used for the event queue.
- `CPU_BOOT_ADDR` defines the firmware-visible CPU boot target address.
- `UBOOT_FW_OFFSET` and `LINUX_FW_OFFSET` describe where different firmware payloads are placed.
- `GOYA_PLL_FREQ_LOW` provides a low-frequency operating point constant.

## Control Flow
No executable flow exists here. Driver boot and interrupt code read these constants when setting up queues, loading firmware images, or programming low-frequency behavior.

## Dependencies
- No included headers.
- Depends on external firmware-loading and interrupt code to interpret these values consistently.

## Integration Points
- Boot code can use `CPU_BOOT_ADDR` and the firmware offsets during image staging.
- Interrupt setup code can map event queue completion handling onto `GOYA_EVENT_QUEUE_MSIX_IDX`.
- Power or clock code can use `GOYA_PLL_FREQ_LOW` as a conservative baseline.

## Risks
- Hard-coded addresses and offsets are hardware-specific and become dangerous if reused across incompatible revisions.
- A stale MSI-X index would misroute completion or event interrupts.

## Test/Build Signals
- Compile-time signal is trivial because the file is constants only.
- Runtime validation comes from correct firmware boot placement and working event queue interrupts.
