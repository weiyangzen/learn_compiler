# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_osdep.h

## Purpose

`ice_osdep.h` provides Linux OS adaptation helpers for the ice driver. It centralizes register access macros, polling wrappers, DMA memory metadata, hardware-to-device lookup, and debug/hex-dump behavior across dynamic-debug and non-dynamic-debug builds.

## Important APIs/Data Structures

- `wr32()`, `rd32()`, `wr64()`, and `rd64()` map hardware register offsets to `writel/readl/writeq/readq` on `hw_addr`.
- `rd32_poll_timeout()` wraps `read_poll_timeout()` for register polling.
- `ice_flush()` reads `GLGEN_STAT` to flush posted writes.
- `ICE_M()` builds shifted unsigned masks.
- `struct ice_dma_mem` stores virtual address, DMA address, and allocation size.
- `ice_hw_to_dev()` converts `struct ice_hw *` to a Linux `struct device *`.
- `ice_debug()`, `ice_debug_array()`, and `ice_debug_array_w_prefix()` provide debug logging and hexdump helpers.

## Control Flow

Most behavior is macro-based. Register macros directly compute `hw_addr + reg` and invoke the appropriate MMIO accessor. Debug macros branch at compile time on `CONFIG_DYNAMIC_DEBUG` and `DEBUG`; in non-dynamic-debug builds `ice_debug()` checks `hw->debug_mask`, while array dumps either call `print_hex_dump_debug()` or manually emits 16-byte chunks through `ice_debug()`.

## Dependencies

- Includes Linux headers for types, ctype, delays, IO, bitops, ethtool, Ethernet definitions, polling, PCI IDs, optional non-atomic 64-bit IO helpers, and UDP tunnel APIs.
- Requires `struct ice_hw` to contain `hw_addr` and `debug_mask` members where macros are used.
- Uses `GLGEN_STAT`, `KBUILD_MODNAME`, `DUMP_PREFIX_OFFSET`, and device logging APIs.

## Integration Points

- This is a foundational include for low-level driver code that needs MMIO or debug output.
- Register access macros are used by initialization, AdminQ, NVM, parser, and data-path setup code.
- Debug helpers provide consistent instrumentation for parser, NVM, and other subsystems without each file duplicating dynamic-debug logic.

## Risks

- MMIO macros trust the caller-provided register offset and `hw_addr`; bad offsets or uninitialized hardware mappings can fault or corrupt device state.
- `wr64/rd64` require correct platform support; the header includes non-atomic lo-hi helpers only when `CONFIG_64BIT` is absent.
- Manual hex dump fallback stores `len` in `u16`, so very large dumps would be truncated by the local type.
- Debug macros can evaluate arguments under different compile-time paths, so side-effecting debug arguments should be avoided.

## Test/Build Signals

- Build matrix coverage should include dynamic-debug, non-dynamic-debug, `DEBUG`, non-`DEBUG`, 32-bit, and 64-bit configurations.
- Runtime smoke tests should verify basic register read/write and polling paths on supported hardware.
- Debug builds should verify hexdump formatting and that `debug_mask` gating behaves as expected.
