# Research: sources/linux/include/net/mana/shm_channel.h

## Purpose
This header defines the shared-memory bootstrap channel used by MANA to set up the hardware communication channel before normal HWC queues are available.

## Important APIs and Data Structures
It defines shared-memory aperture constants and `struct shm_channel`, which stores the device pointer and MMIO base. Public APIs are `mana_smc_init()`, `mana_smc_setup_hwc()`, and `mana_smc_teardown_hwc()`; setup passes queue IDs, queue addresses, queue depths, PD/GPA memory key, and PF destination IDs.

## Control Flow
The driver initializes the channel with an MMIO base, writes setup data to establish HWC queues, and later tears the bootstrap state down. The setup path can reset the VF and publishes EQ/CQ/RQ/SQ identity and memory parameters to firmware through the aperture.

## Dependencies
It depends on `struct device`, MMIO access through `void __iomem *`, and HWC/GDMA queue parameters supplied by the surrounding MANA driver.

## Integration Points
This is the earliest control-plane integration point between PCI resource mapping in `gdma.h` and HWC creation in `hw_channel.h`.

## Risks
Incorrect aperture offsets, stale reset state, or mismatched queue IDs can prevent all later firmware communication. Since the channel is only 256 bits wide, setup/teardown payload layout must match firmware exactly.

## Test and Build Signals
Build signals are MANA GDMA builds. Runtime signals include HWC setup succeeding after BAR mapping, teardown during remove/reset, and subsequent `mana_hwc_create_channel()` success.
