# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_mem_ops.c

## Purpose

This file implements LiquidIO host access to Octeon core memory through PCI BAR1 mappings. It provides byte-stream reads/writes and 32/64-bit typed accessors exported to other driver modules.

## Important APIs/Data Structures

- `__octeon_pci_rw_core_mem()` is the core read/write routine. It programs BAR1 index `BAR1_INDEX_DYNAMIC_MAP`, splits transfers on BAR1 window boundaries, and restores the original mapping.
- `octeon_pci_fastread()` and `octeon_pci_fastwrite()` handle unaligned byte prefixes/suffixes and aligned 64-bit MMIO transfers.
- `octeon_toggle_bar1_swapmode()` toggles BAR1 byte-swap mode on big-endian builds.
- Exported APIs: `octeon_pci_read_core_mem()`, `octeon_pci_write_core_mem()`, `octeon_read_device_mem64()`, `octeon_read_device_mem32()`, and `octeon_write_device_mem32()`.

## Control Flow

- A read or write first checks whether the target address matches a static console BAR1 mapping. If so, it computes the already mapped address and performs the transfer directly.
- Otherwise it takes `oct->mem_access_lock`, saves the current dynamic BAR1 index register, maps the current core-memory window, copies up to the current 4 MB boundary, advances the host buffer and core address, and repeats.
- After the transfer, the saved BAR1 index value is restored and the lock is released.
- Typed accessors transfer big-endian values and convert to or from CPU endianness at the API boundary.

## Dependencies

- Uses MMIO accessors `readb`, `writeb`, `readq`, `writeq`, spinlocks, and endian conversion helpers.
- Depends on `octeon_device` fields `mmio[1]`, `console_nb_info`, `mem_access_lock`, and BAR1 callback functions in `oct->fn_list`.
- Requires LiquidIO BAR1 constants such as `OCTEON_BAR1_ENTRY_SIZE` and `BAR1_INDEX_DYNAMIC_MAP`.

## Integration Points

- Console, diagnostics, firmware interaction, and chip-specific setup code can read or write Octeon core memory through these exported GPL symbols.
- The static console mapping fast path avoids disturbing the dynamic BAR1 index for console-notification memory.
- BAR1 mapping callbacks are provided by device-specific CN66xx/CN68xx/CN23xx code.

## Risks

- Dynamic BAR1 mapping is global per device; callers must rely on `mem_access_lock` to avoid corrupting each other's windows.
- The 4 MB split calculation is hardware-window-sensitive; an off-by-one would copy through an unmapped address range.
- Endian swap mode is toggled around aligned 64-bit transfers on big-endian builds; early returns or future changes must preserve balanced toggling.
- The byte-stream APIs take arbitrary lengths and host buffers, so callers are responsible for valid memory and device address ranges.

## Test/Build Signals

- Build signal: all exported symbols must link against device-specific BAR1 callback implementations.
- Runtime signal: correct firmware/console memory reads across 4 MB boundaries validate mapping and split logic.
- Failure signal: corrupted readback, stuck BAR1 mappings, or endian-reversed values point to swap-mode or index-restore mistakes.
