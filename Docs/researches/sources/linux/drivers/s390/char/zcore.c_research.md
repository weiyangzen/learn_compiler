# Research: sources/linux/drivers/s390/char/zcore.c

## Purpose
`zcore.c` supports s390 dump IPL environments by exposing Hardware System Area memory for dump tools and preserving enough IPL/re-IPL state to restart the crashed system. It initializes only for dump IPLs without existing oldmem data and provides debugfs controls for HSA size/release and re-IPL triggering.

## Important APIs/Data Structures
`enum arch_id` distinguishes 31-bit and 64-bit dump sources. `struct ipib_info` stores an IPL parameter block pointer and checksum read from lowcore/HSA. Global state tracks HSA availability, debugfs dentries, the copied IPL block, OS info flags, and a single-page `hsa_buf` protected by `hsa_buf_mutex`. The exported helper `memcpy_hsa_iter()` copies HSA contents to an iterator.

## Control Flow
At subsystem init, the driver verifies dump IPL context, initializes debug, initializes SCLP SDIAS access, validates HSA size, marks HSA available, reads the saved architecture mode, rejects 31-bit dumps for the 64-bit tool, initializes boot CPU register save data from HSA, and copies/validates the re-IPL parameter block and OS info flags. It then creates `debugfs/zcore/reipl` and `debugfs/zcore/hsa`, and registers high-priority reboot and panic notifiers that release HSA before other dump/re-IPL paths.

`memcpy_hsa_iter()` reads one HSA page at a time via `sclp_sdias_copy()` and copies requested ranges to the supplied iterator. Writing `0` to the `hsa` file releases HSA through diagnose 308. Writing to `reipl` installs the saved IPL block and issues the appropriate diagnose 308 load command, using special normal-dump handling for CCW IPL blocks.

## Dependencies
The file depends on s390 dump IPL metadata, SCLP SDIAS copy support, diagnose 308, lowcore offsets, save-area helpers, checksum helpers, OS info format, debugfs, panic/reboot notifiers, and iterator copy APIs.

## Integration Points
Dump tooling can use `memcpy_hsa_iter()` to read crashed-system memory and `debugfs/zcore/hsa` to observe/release HSA. The re-IPL debugfs file integrates with s390 IPL control. Notifiers coordinate with panic/reboot/kdump by releasing HSA at high priority.

## Risks
HSA copying is explicitly non-reentrant and uses a shared page buffer, so locking must stay intact. Incorrect checksum or address handling for the saved IPL block can make re-IPL unsafe. Releasing HSA is irreversible for the dump session. Initialization tolerates corrupted OS info flags to keep dump processing available, but that can change clear-vs-normal re-IPL behavior.

## Test/Build Signals
Build coverage requires s390 dump, SCLP, debugfs, and OS info APIs. Runtime signals include no initialization outside dump IPL, debug messages showing dump IPL type, rejection of 31-bit dump sources, `debugfs/zcore/hsa` reporting HSA size then zero after release, successful HSA reads through dump tooling, and re-IPL debugfs writes invoking diagnose 308 paths.
