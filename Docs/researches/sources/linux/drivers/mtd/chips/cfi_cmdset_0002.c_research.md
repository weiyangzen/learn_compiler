# Research: sources/linux/drivers/mtd/chips/cfi_cmdset_0002.c

## Purpose

`cfi_cmdset_0002.c` implements the MTD CFI command-set driver for AMD/Fujitsu/Spansion-compatible NOR flash command set 0002, with aliases for command sets 0006 and 0701. It registers MTD operations for reads, word and buffered writes, variable or whole-chip erase, OTP/SecSi access, panic writes, synchronization, suspend/resume, and reset on reboot. It also applies a large set of vendor fixups for boot-block geometry, buffer programming, sector erase commands, Atmel/FWH locking, Advanced Sector Protection PPB locking, and M29EW erase-suspend behavior.

## Important APIs and Data Structures

- Exported entry points are `cfi_cmdset_0002()`, `cfi_cmdset_0006()`, and `cfi_cmdset_0701()`.
- `cfi_amdstd_chipdrv` provides the MTD chip-driver destroy hook.
- The created `mtd_info` installs `_erase`, `_write`, `_read`, `_sync`, `_suspend`, `_resume`, OTP callbacks, `_panic_write`, and a reboot notifier. Fixups may switch `_write` to `cfi_amdstd_write_buffers()`, `_erase` to `cfi_amdstd_erase_chip()`, or lock methods to FWH, Atmel, or PPB implementations.
- `struct cfi_pri_amdstd` in `cfi->cmdset_priv` stores AMD/Fujitsu extended query data, including boot-block location, erase-suspend support, software polling features, write-buffer support, and protection metadata.
- `enum cfi_quirks` currently includes `CFI_QUIRK_DQ_TRUE_DATA`, altering ready/value comparison.
- `struct ppb_lock` records per-sector PPB lock state while an unlock-all operation is followed by relocking sectors outside the requested range.

## Control Flow

`cfi_cmdset_0002()` allocates and initializes `mtd_info`, sets default operations and buffer size, reads the AMD/Fujitsu primary extension table in CFI mode, validates supported version range 1.0 through 1.5, applies fixups, optionally enables PPB lock methods from a device-tree property, handles top-boot erase-region swapping, and initializes unlock addresses. JEDEC mode applies JEDEC fixups instead. It then applies generic fixups, sets per-chip timing and wait queues, assigns `map->fldrv`, and calls `cfi_amdstd_setup()`.

`cfi_amdstd_setup()` computes device size and erase-region layout, allocates `mtd->eraseregions`, verifies region total size, takes a module reference, registers the reboot notifier, and returns the MTD instance.

Access control is centered on `get_chip()` and `put_chip()`. `get_chip()` waits for status-mode readiness, permits idle/query states, suspends erases when CFI capabilities and target addresses allow it, refuses shutdown, and sleeps on a wait queue for conflicting states. `put_chip()` resumes suspended erases using the configured sector erase command and M29EW fixups when needed.

Read path uses `cfi_amdstd_read()` to walk chip boundaries and `do_read_onechip()` to put the chip in array mode before `map_copy_from()`.

OTP/SecSi support is implemented through `cfi_amdstd_otp_walk()`. For M29EW devices it discovers factory versus user-lockable OTP areas through query and lock-register commands. The walk function returns `otp_info` records or dispatches read, write, and lock actions to helpers that enter/exit OTP mode and use the common write-one-word path.

Word writes use AMD unlock command sequences (`0xAA`, `0x55`, `0xA0`), VPP control, cache invalidation, optional XIP interrupt handling, retry on failures, and `chip_good()` or status-register polling for completion. `cfi_amdstd_write_words()` handles unaligned head and tail by reading the old flash word and merging partial bytes before programming.

When enabled, buffered writes use the write-buffer load/program sequence (`0x25`, word count, data, `0x29`) and poll the final datum. On failure, `do_write_buffer_reset()` issues the AMD write-buffer reset sequence. `cfi_amdstd_write_buffers()` handles alignment, write-buffer boundaries, and fallback to word writes for short tails.

`_panic_write` bypasses normal locking and tries to reset/wait/program directly so panic logs can be stored even when normal driver state is unreliable. Erase supports both sector erase and, for selected one-region devices, whole-chip erase. Both paths issue AMD erase command sequences, poll readiness, retry failures, and reset on persistent errors.

Atmel locking uses vendor-specific lock/unlock sequences. PPB locking enters the PPB command set, performs per-sector lock or whole-chip unlock, and for partial unlocks snapshots all sector locks, unlocks the chip, then relocks sectors outside the requested range. Sync waits until all chips are idle, suspend marks idle chips as power-management suspended, resume resets chips to array mode, and destroy/reset paths make flash safe for reboot or unload.

## Dependencies

This driver depends on the MTD CFI/map layers, `fwh_lock.h`, Linux device-tree helpers for optional PPB enablement, XIP helpers under `CONFIG_MTD_XIP`, reboot notifiers, and standard kernel synchronization/wait APIs. It is built by `CONFIG_MTD_CFI_AMDSTD` and relies on `CONFIG_MTD_CFI_UTIL` selected by Kconfig.

## Integration Points

- Generic CFI/JEDEC probing dispatches to this file for AMD/Fujitsu command sets.
- The MTD core exposes the generated operation table to filesystems, UBI, block translation layers, mtdchar, pstore/oops, and other MTD users.
- Device tree property `use-advanced-sector-protection` can switch lock operations to PPB when the CFI extension reports support.
- Panic logging integrates through `_panic_write`, primarily for mtdoops-style users.
- Reboot notifier resets flash to read-array mode before firmware fetches from NOR again.

## Risks

- AMD-style polling may use DQ toggle comparison or status-register readiness depending on CFI 1.5 features; wrong detection can report premature success or false timeout.
- PPB unlock semantics are global to a chip; the relock-after-unlock algorithm must accurately preserve lock state outside the requested range.
- Panic write intentionally ignores normal locking, so it trades consistency for best-effort panic log persistence.
- M29EW and other vendor fixups affect erase suspend/resume timing and command choice; regressions may only appear on specific chips.
- Buffered write code notes interleaved mode as not fully tested, making geometry changes risky.
- OTP/SecSi programming and locking are irreversible and must be validated carefully on real hardware.
- Suspend refuses active operations; callers must be prepared for `-EAGAIN`.

## Test and Build Signals

- Build configurations should cover `CONFIG_MTD_CFI_AMDSTD`, `CONFIG_OF`, `CONFIG_MTD_XIP`, buffered writes, and word-write fallback.
- Probe tests should include CFI and JEDEC devices, boot-block top/bottom region ordering, missing primary extension fallback, unlock-address setup, and fixup-triggered write/erase/lock operation replacement.
- Runtime tests should cover reads across chip boundaries, unaligned writes, buffer writes, sector erase, chip erase on single-region devices, erase suspend during reads, panic write, Atmel/FWH/PPB lock modes, OTP info/read/write/lock, suspend/resume, and reboot reset.
- Expected error signals include software timeout logs, chip-not-ready messages, write-buffer reset paths, PPB sector-limit errors, and `-EIO` from status-register error bits.
