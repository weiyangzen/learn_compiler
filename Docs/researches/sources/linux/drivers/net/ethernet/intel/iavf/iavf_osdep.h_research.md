# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_osdep.h

## Purpose

`iavf_osdep.h` provides Linux OS adaptation primitives for shared iavf code. It wraps MMIO register access, flush behavior, memory-tracking structs, DMA allocation naming, and debug logging in forms expected by the driver and shared AdminQ code.

## Important APIs/Data Structures

- `wr32()` and `rd32()` perform 32-bit MMIO writes and reads relative to `hw_addr`.
- `wr64()` and `rd64()` perform 64-bit MMIO writes and reads; the header includes the low-first nonatomic helper for 32-bit kernels.
- `iavf_flush()` reads `IAVF_VFGEN_RSTAT` to flush posted MMIO writes.
- `struct iavf_dma_mem` tracks DMA memory virtual address, physical/DMA address, and size.
- `iavf_allocate_dma_mem()` macro maps the shared-code allocation name to the Linux implementation `iavf_allocate_dma_mem_d()`.
- `struct iavf_virt_mem` tracks heap allocation pointer and size for shared-code virtual memory.
- `iavf_debug()` prints a PCI-address-prefixed info message when the requested debug mask is enabled in `hw->debug_mask`.

## Control Flow

This header contains no runtime state machine. It supplies inline-style macros used by the rest of the driver. Register access macros calculate `hw_addr + reg` and call Linux I/O accessors. Debug logging checks the bitmask before emitting `pr_info()`.

DMA and virtual allocation lifecycle is split: this header defines data containers and maps names, while allocation/free implementations live in `iavf_main.c`.

## Dependencies

- Linux headers for fixed-width types, Ethernet/VLAN/TCP definitions, PCI structures, and MMIO access.
- `linux/io-64-nonatomic-lo-hi.h` for 64-bit I/O accessor support on 32-bit kernels.
- Hardware structures must expose `hw_addr`, `debug_mask`, and bus location fields.
- `IAVF_VFGEN_RSTAT` must be defined by the hardware register headers pulled in by includers.

## Integration Points

- Shared AdminQ and hardware code uses these wrappers instead of directly calling Linux allocation or MMIO APIs.
- `iavf_main.c` implements `iavf_allocate_dma_mem_d()`, `iavf_free_dma_mem()`, `iavf_allocate_virt_mem()`, and `iavf_free_virt_mem()` for the structs declared here.
- Register access macros are used throughout `iavf_main.c` for interrupt control, RSS programming, reset polling, and AQ error checks.
- `iavf_debug()` integrates shared-code debug masks with Linux logging.

## Risks

- The macros assume `hw_addr` is a valid mapped BAR pointer. Use before successful `ioremap()` or after `iounmap()` would fault.
- `wr64()`/`rd64()` are nonatomic on 32-bit kernels by design; callers must not assume atomic 64-bit device transactions unless hardware semantics allow it.
- `iavf_flush()` reads a specific status register; if hardware access is already failed or reset, flush reads may return sentinel values handled elsewhere.
- Debug logging uses `pr_info()` and can be noisy if broad masks are enabled.

## Test/Build Signals

- Build validation should confirm all includers have register definitions and the shared allocation function declarations.
- Runtime register-access validation is indirect through driver init, interrupt enable/disable, reset handling, RSS programming, and AQ operation.
- DMA wrapper correctness is exercised by AdminQ initialization and teardown.
- No standalone unit tests are present for this header.
