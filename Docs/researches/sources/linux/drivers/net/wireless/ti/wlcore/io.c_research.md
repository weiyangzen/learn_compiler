# Research: sources/linux/drivers/net/wireless/ti/wlcore/io.c

## Purpose
`io.c` implements common wlcore bus and address-partition operations. It sets bus block size, enables/disables/synchronizes interrupts, translates firmware virtual addresses through the active partition map, programs hardware partition registers, and delegates reset/init to bus-specific interface operations.

## Important APIs and Data Structures
- `wl1271_set_block_size()` calls `wl->if_ops->set_block_size()` with `WL12XX_BUS_BLOCK_SIZE` when supported.
- Interrupt helpers are `wlcore_disable_interrupts()`, `wlcore_disable_interrupts_nosync()`, `wlcore_enable_interrupts()`, and `wlcore_synchronize_interrupts()`.
- `wlcore_translate_addr()` maps an address through `wl->curr_part.mem`, `reg`, `mem2`, and `mem3`.
- `wlcore_set_partition()` stores a new `struct wlcore_partition_set` in `wl->curr_part` and writes partition start/size registers.
- `wl1271_io_reset()` and `wl1271_io_init()` call optional bus `if_ops` reset/init hooks.

## Control Flow
Address translation checks the active partition ranges in order: memory, register, memory2, and memory3. It subtracts the virtual partition start and adds the physical offset made by preceding partition sizes. Out-of-range addresses warn and translate to zero.

Partition programming copies the requested partition set, logs the ranges, then writes hardware partition registers through raw 32-bit IO. It programs part0 through part3 start/size addresses and returns on the first write failure. Interrupt and bus-init helpers are direct wrappers around kernel IRQ APIs or interface callbacks.

## Dependencies
The file includes Linux module/platform/SPI/interrupt headers plus `wlcore.h`, `debug.h`, `wl12xx_80211.h`, `io.h`, and `tx.h`. It relies on bus `if_ops`, wlcore partition structures, register constants from `io.h`, and kernel IRQ primitives.

## Integration Points
All translated reads/writes in `io.h` depend on `wlcore_translate_addr()` and the current partition set programmed by `wlcore_set_partition()`. Command mailbox IO, event mailbox IO, debugfs raw memory access, firmware boot, and chip-specific code use these helpers. Interrupt wrappers are used by core IRQ lifecycle and suspend/resume paths.

## Risks
Incorrect partition settings make all translated IO target wrong physical addresses. Out-of-range translation returns zero after warning, which can turn bugs into reads/writes at physical zero if callers continue. `wlcore_set_partition()` updates `wl->curr_part` before confirming hardware writes, so a failed programming sequence can leave software and hardware partition state inconsistent. The part3 write comments describe wl12xx/wl18xx register layout conflict, so changes must preserve variant compatibility.

## Test and Build Signals
Build checks exported symbols and inline callers in `io.h`. Runtime signals include successful bus block-size setup, firmware boot partition changes, command and event mailbox access, clean IRQ enable/disable sequencing, debug logs under `DEBUG_IO`, and absence of IO-failed flags during normal traffic.
