# Research: sources/linux/drivers/usb/host/ehci-mem.c

## Purpose
This file manages EHCI host-controller memory objects shared between software and hardware. It allocates and frees DMA pools for queue heads, queue transfer descriptors, isochronous descriptors, split isochronous descriptors, the periodic frame list, and software shadow state.

## Important APIs and Data Structures
- `ehci_qtd_init()`, `ehci_qtd_alloc()`, and `ehci_qtd_free()` initialize and manage QTD objects from the `ehci_qtd` DMA pool.
- `ehci_qh_alloc()` and `qh_destroy()` allocate/destroy queue heads, including their hardware QH object and dummy QTD.
- `ehci_mem_init()` creates all DMA pools, allocates the async QH, periodic table, optional dummy QH, and `pshadow`.
- `ehci_mem_cleanup()` releases all memory created by `ehci_mem_init()`.
- Key data structures are `struct ehci_qtd`, `struct ehci_qh`, `struct ehci_qh_hw`, `struct ehci_itd`, `struct ehci_sitd`, and the periodic shadow array.

## Control Flow
- `ehci_mem_init()` creates QTD, QH, ITD, and SITD DMA pools with 32-byte alignment and 4 KiB boundary restrictions required by EHCI hardware.
- It allocates `ehci->async`, then allocates coherent DMA memory for the periodic schedule with size `ehci->periodic_size`.
- If `ehci->use_dummy_qh` is set, every periodic entry points at a dummy QH; otherwise entries are initialized to `EHCI_LIST_END`.
- It allocates the software shadow periodic table with `kcalloc()` and returns success only after all required allocations are present.
- On any failure, it logs and calls `ehci_mem_cleanup()` to unwind partial state.
- Cleanup destroys async/dummy QHs, destroys all DMA pools, frees the periodic coherent allocation, and frees the shadow array.

## Dependencies
- This file is included by `ehci-hcd.c` and depends on EHCI definitions, register endian helpers, DMA pool APIs, coherent DMA APIs, and list helpers.
- `ehci_to_hcd(ehci)->self.sysdev` supplies the DMA device for pools and coherent allocation.
- QH/QTD users in `ehci-q.c`, `ehci-sched.c`, and `ehci-hcd.c` depend on these allocation helpers.

## Integration Points
- `ehci_init()` calls `ehci_mem_init()` as part of HCD setup.
- `ehci_stop()` and error paths in `ehci_setup()` call `ehci_mem_cleanup()`.
- Transfer submission paths allocate QTDs/QHs through these helpers and assume dummy QTDs are present for safe queue advancement.
- Periodic scheduling uses `ehci->periodic`, `ehci->periodic_dma`, and `ehci->pshadow` initialized here.

## Risks
- Hardware DMA structures must meet alignment and 4 KiB boundary constraints; changing pool parameters can break controller fetches.
- `qh_destroy()` BUGs if a QH still has QTDs or a next pointer, so callers must unlink and drain schedules before destruction.
- Cleanup order matters because QHs contain dummy QTDs from the QTD pool.
- The periodic table size must be finalized before `ehci_mem_init()` or coherent memory and shadow size will mismatch runtime schedule assumptions.
- Allocation flags are propagated inconsistently in one place: `ehci_qh_alloc()` uses `GFP_ATOMIC` for the software QH wrapper regardless of the `flags` argument, so callers should not assume sleeping allocation for that part.

## Test and Build Signals
- Build coverage comes through `CONFIG_USB_EHCI_HCD` because the file is included in `ehci-hcd.c`.
- Runtime startup should allocate pools and periodic memory without "couldn't init memory" logs.
- Memory-failure injection should verify partial allocations are unwound without leaks.
- Stop/remove tests should run with active and recently unlinked transfers to ensure schedules are drained before `qh_destroy()`.
- DMA-debug and USB stress tests can reveal alignment, mapping, or use-after-free issues in these structures.
