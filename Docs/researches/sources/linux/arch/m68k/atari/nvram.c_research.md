# Research: sources/linux/arch/m68k/atari/nvram.c

## Purpose
Implements Atari CMOS/NVRAM access, checksum maintenance, userspace read/write helpers, and a descriptive `/proc/driver/nvram` view.

## Important APIs/Data Structures
Defines byte count `NVRAM_BYTES`, checksum helpers `__nvram_check_checksum()` and `__nvram_set_checksum()`, exported interfaces `atari_nvram_set_checksum()`, `atari_nvram_initialize()`, `atari_nvram_read()`, `atari_nvram_write()`, `atari_nvram_get_size()`, and proc helper `atari_nvram_proc_read()`.

## Control Flow
All hardware byte access occurs under `rtc_lock` because of the indexed RTC/NVRAM interface. Read and write operations first validate checksum, then transfer bytes and refresh checksum after writes. The proc path snapshots the whole NVRAM and renders human-readable boot preference, SCSI, language, date, delay, and video-mode fields, especially for Falcon systems.

## Dependencies
Depends on MC146818 RTC macros, `rtc_lock`, procfs/seq_file support, and Atari machine/hardware detection.

## Integration Points
Built conditionally from the Atari Makefile. It is the machine-specific backend behind generic NVRAM operations and a platform-specific proc status view.

## Risks
Checksum validation causes all reads and writes to fail with `-EIO` when contents are corrupt, which is safe but unforgiving. The code assumes a fixed Atari byte layout inside general-purpose NVRAM. Concurrent direct RTC users must obey the same lock discipline.

## Test/Build Signals
Validation is successful checksum-preserving reads/writes and correct `/proc/driver/nvram` rendering on TT/Falcon-class systems with the relevant clock hardware.
