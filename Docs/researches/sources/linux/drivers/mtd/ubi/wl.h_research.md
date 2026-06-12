# Research: sources/linux/drivers/mtd/ubi/wl.h

## Purpose

`wl.h` is the private wear-leveling companion header that selects fastmap-aware helper declarations and inline initialization behavior for `wl.c`. It isolates the differences between `CONFIG_MTD_UBI_FASTMAP` and non-fastmap builds.

## Important APIs And Data Structures

- Under `CONFIG_MTD_UBI_FASTMAP`, the header declares fastmap work and selection helpers such as `update_fastmap_work_fn()`, `find_anchor_wl_entry()`, `next_peb_for_wl()`, `need_wear_leveling()`, `ubi_fastmap_close()`, and `may_reserve_for_fm()`.
- `ubi_fastmap_init()` is an inline helper that adjusts the WL reserved PEB count for fastmap storage/pools and initializes `ubi->fm_work`.
- Without fastmap, it declares only `get_peb_for_wl()`, provides no-op `ubi_fastmap_close()` and `ubi_fastmap_init()`, and makes `may_reserve_for_fm()` return the candidate entry unchanged.

## Control Flow

The header does not run standalone control flow. Its inline `ubi_fastmap_init()` participates in `ubi_wl_init()` by increasing the reserved PEB count enough to store two fastmaps and fill pools unless fastmap is disabled. Conditional declarations determine whether `wl.c` includes `fastmap-wl.c` for the fastmap implementation or uses the local non-fastmap `ubi_wl_get_peb()` implementation.

## Dependencies

`wl.h` assumes `struct ubi_device`, `struct ubi_wl_entry`, `struct rb_root`, and fastmap fields are already defined by including `ubi.h` before this header. It also depends on kernel workqueue types for `INIT_WORK()` in fastmap builds.

## Integration Points

`wl.c` includes this file to abstract fastmap-specific PEB selection, anchor reservation, close, and initialization hooks. Fastmap code uses these declarations to cooperate with WL free-tree management while non-fastmap builds compile out the behavior.

## Risks

The function declarations are `static` because implementations live in `wl.c` or included `fastmap-wl.c`; signature drift between declaration and implementation would be compile-time visible but easy to miss during config-limited builds. The fastmap reserve calculation directly changes available PEB accounting, so incorrect `fm_size`, `leb_size`, or pool reserve values can starve normal WL operation. Non-fastmap stubs must preserve WL behavior by returning the original PEB candidate.

## Test/Build Signals

The key build signal is compiling `wl.c` both with and without `CONFIG_MTD_UBI_FASTMAP`. Runtime signals in fastmap builds include correct reservation counts, initialized fastmap work, anchor PEB reservation, and clean fastmap close. Non-fastmap runtime should show unchanged WL PEB selection and no fastmap work scheduling.
