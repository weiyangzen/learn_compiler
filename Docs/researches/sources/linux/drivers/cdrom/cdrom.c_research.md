# Research: sources/linux/drivers/cdrom/cdrom.c

## Purpose
This is the Linux uniform CD-ROM layer. It provides shared registration, open/release policy, media-change tracking, audio/DVD/MMC ioctl translation, write-feature probing, and sysctl exposure for low-level optical drivers that implement `struct cdrom_device_ops`.

## Important APIs/Data Structures
- Global state: module parameters (`autoclose`, `autoeject`, `lockdoor`, `check_media_type`, `mrw_format_restart`, `debug`), `cdrom_mutex`, and `cdrom_list`.
- Primary exported APIs: `register_cdrom()`, `unregister_cdrom()`, `cdrom_open()`, `cdrom_release()`, `cdrom_ioctl()`, `cdrom_check_events()`, `cdrom_multisession()`, `cdrom_read_tocentry()`, `cdrom_get_last_written()`, `cdrom_mode_sense()`, `cdrom_mode_select()`, `cdrom_probe_write_features()`, `init_cdrom_command()`, `cdrom_dummy_generic_packet()`.
- Core object contract: `struct cdrom_device_info` plus its `ops` table (`struct cdrom_device_ops`) from `<linux/cdrom.h>`.
- Important helper families:
  - media/profile probing: MRW/DVD-RAM/random-writable helpers
  - open/close policy: `open_for_data()`, `cdrom_open_write()`, `cdrom_dvd_rw_close_write()`, `cdrom_mrw_exit()`
  - event handling: `signal_media_change()`, `cdrom_update_events()`, `media_changed()`
  - ioctl engines: generic dispatch in `cdrom_ioctl()` and MMC packet-based dispatch in `mmc_ioctl()`
  - sysctl plumbing under `/proc/sys/dev/cdrom`

## Control Flow
- Drivers register a `cdrom_device_info` via `register_cdrom()`, which validates the ops table against capability bits, initializes policy defaults, sets disk read-only status, and adds the device to the global list.
- `cdrom_open()` increments use count, optionally performs a lightweight nonblocking open, otherwise runs `open_for_data()` to verify tray/disc state, possibly close the tray, inspect track layout, call the low-level `open`, and optionally lock the door.
- Writable opens probe media/profile state and only allow writes for supported media paths such as MRW, DVD-RAM, random-writable RAM, MO, or certain DVD rewritable profiles.
- `cdrom_release()` decrements use count, performs close-out actions when the final reference drops (flush/finalize DVD+RW, MRW exit, unlock/eject policy), then calls the low-level release.
- `cdrom_ioctl()` first handles uniform-layer ioctls directly, then routes MMC/SCSI-style packet ioctls through `mmc_ioctl()` when `CDC_GENERIC_PACKET` is available, and finally falls back to legacy audio-oriented device ops.
- Sysctl registration exposes driver-wide settings and an information dump of all registered drives; writes update current devices’ option bits in place.

## Dependencies
- Block layer, `gendisk`, `block_device`, queue limits, and disk event infrastructure.
- SCSI/MMC command set concepts through packet commands and `<scsi/scsi_common.h>`.
- User-copy helpers, proc/sysctl infrastructure, capabilities, and compatibility syscall handling.
- Low-level optical drivers must implement subsets of `struct cdrom_device_ops`.

## Integration Points
- This file is the shared midlayer used by many optical device drivers; they integrate by filling `cdrom_device_info` and delegating common operations here.
- User space interacts through standard CDROM ioctls, open flags, and `/proc/sys/dev/cdrom/*`.
- The block layer sees read-only state propagated from probed write capability and receives media-change information through buffered event handling.
- MMC-capable devices benefit from generic packet-command implementations without duplicating that logic in each low-level driver.

## Risks
- The file mixes policy, protocol translation, and device-specific compatibility behaviors accumulated over many years; regressions can surface only on niche optical media or old changers.
- Event buffering is explicitly called out as lacking proper locking, so concurrent `check_events`/ioctl consumers can race.
- Open/write eligibility depends on many legacy capability bits and side effects on `cdi->mask`; drivers must call helpers in the right order.
- Packet-command fallback paths have subtle retries and format conversions, especially for CDDA reads and READ_CD vs READ_10 fallback.

## Test/Build Signals
- Build signal: `CONFIG_CDROM` produces `cdrom.o`; module init registers sysctl support.
- Driver-integration signal: low-level drivers should successfully call `register_cdrom()` and expose expected ioctls/open behavior.
- Runtime signals: tray close/eject policy, audio playback ioctls, DVD auth/read-structure ioctls, multisession queries, media-change reporting, and writable-media handling all exercise distinct paths.
- Failure signals include capability/ops mismatches at registration, `-ENOMEDIUM`/`-EMEDIUMTYPE` on open, packet-command errors on MMC ioctls, and sysctl info-buffer truncation warnings.
