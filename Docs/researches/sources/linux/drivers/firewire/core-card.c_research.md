# Research: sources/linux/drivers/firewire/core-card.c

## Purpose
This file implements FireWire card lifecycle, config ROM generation, global card/descriptor registration, bus reset scheduling, bus-manager contention, gap-count/root selection, workqueue setup, safe card removal, and cycle-time reads.

## Important APIs/Data Structures
Exports include `fw_compute_block_crc()`, `fw_core_add_descriptor()`, `fw_core_remove_descriptor()`, `fw_schedule_bus_reset()`, `fw_card_initialize()`, `fw_card_add()`, `fw_card_release()`, `fw_core_remove_card()`, and `fw_card_read_cycle_time()`. Internal globals include `card_mutex`, `card_list`, `descriptor_list`, `descriptor_count`, `tmp_config_rom`, and `config_rom_length`. The file also defines a dummy card-driver template used after card shutdown to fail late I/O without calling an unloaded hardware driver.

## Control Flow
Descriptor add/remove validates ROM descriptor block lengths, updates global descriptor lists, regenerates config ROMs, and asks each card driver to publish the new ROM. Card add allocates per-card isochronous and asynchronous workqueues, generates the initial config ROM, enables the hardware, and links the card globally. Bus reset requests are coalesced in delayed work, guarded by the IEEE reset delay. Bus-manager work contends for BM through compare-swap to the IRM, may force root/gap-count changes via PHY config and reset, and allocates the broadcast channel when appropriate. Removal disables contender/link state, schedules a reset, unlinks the card, switches most callbacks to dummy implementations, drains workqueues, disables hardware, cancels transactions, destroys nodes, waits for references, and destroys workqueues.

## Dependencies
It depends on CRC-ITU-T, Linux workqueues, completions, krefs, spinlocks/mutexes, FireWire constants, `core.h`, transaction APIs (`fw_run_transaction()`, `fw_send_phy_config()`, `fw_cancel_pending_transactions()`), topology destruction, iso resource management, and trace events. Hardware-specific behavior is delegated through `struct fw_card_driver`.

## Integration Points
Controller drivers call `fw_card_initialize()`, `fw_card_add()`, and `fw_core_remove_card()`. Transaction, topology, cdev, and device code depend on the initialized card fields and workqueues. Descriptor registration is used by core transaction init and cdev descriptor ioctls to expose local config ROM entries.

## Risks
Bus-manager contention releases and reacquires `card->lock` around blocking transactions, so generation and node pointers must be revalidated carefully. Removal relies on the dummy-driver switch plus drained workqueues to avoid use-after-unload. Config ROM size is capped at 256 quadlets and descriptor validation is minimal. The source contains duplicated comment text in one reset-path comment, but no apparent duplicate executable statement in this file.

## Test/Build Signals
Build signals are `firewire-core.o` linking with exported symbols. Runtime signals include config ROM CRC correctness, card add/remove without leaked references, bus resets after descriptor updates, trace events for reset scheduling/handling, and successful cycle-time reads until dummy driver takeover returns `-ENODEV`.
