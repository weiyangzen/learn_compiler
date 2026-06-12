# Research: sources/linux/drivers/block/z2ram.c

## Purpose
This Amiga-specific driver exposes unused Zorro II RAM, Chip RAM, or selected memory-list entries as a block device (`z2ram`). It is effectively a RAM disk backed by platform memory discovered and claimed at open time.

## Important APIs/Data Structures
- Global mapping state: `z2ram_map`, `z2ram_size`, `z2_count`, `chip_count`, `list_count`, and `current_device`.
- Device minors encode backing-source selection: combined Zorro+Chip, Zorro only, Chip only, or one of four memory-list entries.
- blk-mq hooks: `z2_queue_rq()` handles all data transfer for a single queue.
- Disk registration helpers: `z2ram_register_disk()`, shared `tag_set`, and `z2_fops`.

## Control Flow
- `z2_init()` checks `MACH_IS_AMIGA`, registers major `Z2RAM_MAJOR`, allocates a one-queue blk-mq tag set, and registers up to eight one-minor disks.
- `z2_open()` serializes activation with `z2ram_mutex`. The first opener picks the backing source based on `first_minor`, allocates `z2ram_map`, populates it from `zorro_unused_z2ram`, `amiga_chip_alloc()`, or a chosen `m68k_memory[]` entry, then sets disk capacity.
- `z2_queue_rq()` validates request bounds, locks `z2ram_lock`, translates logical offsets through `z2ram_map`, and copies request payloads between the bio buffer and the chosen RAM chunks.
- `z2_release()` currently does not tear the mapping down; it only gates access through `current_device`.
- `z2_exit()` unregisters disks and blkdev state, returns claimed Zorro bits, frees Chip RAM allocations, and releases `z2ram_map`.

## Dependencies
- Linux block APIs: blk-mq request handling, gendisk registration, capacity management.
- Amiga/m68k platform services: `zorro_unused_z2ram`, `amiga_chip_avail`, `amiga_chip_alloc/free`, `m68k_memory`, and optional remapping helpers.
- Generic allocation and locking helpers from the kernel.

## Integration Points
- Integrates with the block layer as multiple minor devices that all share one global backing-selection state.
- Integrates with Amiga memory-discovery state by claiming and later returning Zorro II chunks and Chip RAM pages.

## Risks
- The driver keeps one global active mapping, so different minors cannot be opened independently; later opens fail with `-EBUSY`.
- `z2_release()` does not unmap or free anything, so teardown is effectively deferred to module exit.
- Request handling assumes `bio_data(req->bio)` is sufficient and walks only the current request bytes, which keeps the implementation simple but tightly constrained.
- The code is heavily platform-specific and depends on legacy Amiga memory models.

## Test/Build Signals
- Build signals are straightforward: successful compilation on Amiga-enabled kernels and blk-mq disk registration.
- Runtime signals are kernel logs showing how much Zorro II or Chip RAM was claimed, correct device capacities, successful reads/writes within bounds, and `bad access` logs on out-of-range requests.
