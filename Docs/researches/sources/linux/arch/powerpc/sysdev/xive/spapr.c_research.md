# Research: sources/linux/arch/powerpc/sysdev/xive/spapr.c

## Purpose
This file implements the pSeries/sPAPR XIVE backend. It adapts the generic XIVE core to the PAPR hypervisor hcall interface, manages guest-visible interrupt ranges with bitmaps, configures event queues for partition CPUs, and handles secure-guest page sharing for queue memory.

## Important APIs/data structures
- `struct xive_irq_bitmap`: tracks allocatable LISN/IRQ ranges with `bitmap`, `base`, `count`, `lock`, and list linkage.
- Backend-global state:
  - `LIST_HEAD(xive_irq_bitmaps)`
  - `xive_queue_shift`
- Hcall wrapper helpers:
  - `plpar_int_reset()`
  - `plpar_int_get_source_info()`
  - `plpar_int_set_source_config()`
  - `plpar_int_get_source_config()`
  - `plpar_int_get_queue_info()`
  - `plpar_int_set_queue_config()`
  - `plpar_int_sync()`
  - `plpar_int_esb()`
- Core backend callbacks:
  - `xive_spapr_populate_irq_data()`
  - `xive_spapr_configure_irq()`
  - `xive_spapr_setup_queue()` / `xive_spapr_cleanup_queue()`
  - `xive_spapr_update_pending()`
  - `xive_spapr_get_ipi()` / `xive_spapr_put_ipi()`
- `xive_spapr_ops`: concrete `struct xive_ops`.

## Control flow
- IRQ-range allocator:
  - `xive_irq_bitmap_add()` consumes DT-provided LISN ranges and allocates one bitmap per range.
  - `xive_irq_bitmap_alloc()` scans the list under per-bitmap spinlocks to reserve an IPI source number.
  - `xive_irq_bitmap_free()` releases it back.
- Hcall retry behavior:
  - `plpar_busy_delay_time()` interprets `H_BUSY` and `H_LONG_BUSY_*`.
  - Each hcall wrapper retries until the busy condition clears, logging terminal failures.
- IRQ source setup:
  - `xive_spapr_populate_irq_data()` queries source metadata, marks HCALL-backed ESB cases with `XIVE_IRQ_FLAG_H_INT_ESB`, and otherwise maps EOI/trigger pages.
  - `xive_spapr_configure_irq()` and `xive_spapr_get_irq_config()` translate core requests into source-config hcalls.
- Queue setup:
  - `xive_spapr_setup_queue()` allocates queue storage and calls `xive_spapr_configure_queue()`.
  - `xive_spapr_configure_queue()` initializes software ring fields, retrieves EOI/notification metadata, programs the queue via hcall, then shares the page with the ultravisor if running as a secure guest.
  - `xive_spapr_cleanup_queue()` disables the queue, unshares the page if needed, and frees it.
- Interrupt acknowledgement:
  - `xive_spapr_update_pending()` performs an OS-ring ACK load from TIMA, memory-barriers queue access, then records pending priority if the NSR EO bit is set.
- Backend init:
  - `xive_spapr_init()` first checks whether firmware allows XIVE disablement, finds the `"ibm,power-ivpe"` node, maps the OS TIMA ring, derives an allowed Linux priority from `ibm,plat-res-int-priorities`, seeds the IRQ bitmap allocator from `ibm,xive-lisn-ranges`, chooses an EQ size, and calls `xive_core_init()`.

## Dependencies
- PAPR hypervisor interfaces: `plpar_hcall*`, hcall constants like `H_INT_GET_SOURCE_INFO`, and long-busy delay semantics.
- Generic XIVE core through `xive_core_init()`, queue allocation, and backend callback contracts.
- Device tree properties:
  - `ibm,xive-lisn-ranges`
  - `ibm,xive-eq-sizes`
  - `ibm,plat-res-int-priorities`
  - `ibm,architecture-vec-5`
- Secure-guest support via `is_secure_guest()`, `uv_share_page()`, and `uv_unshare_page()`.
- PowerPC pSeries boot path via `machine_arch_initcall(pseries, xive_core_debug_init)`.

## Integration points
- Provides the `"spapr"` backend selected during pSeries boot.
- Supplies ESB access through `xive_spapr_esb_rw()` for sources that must be managed with `H_INT_ESB` instead of MMIO mappings.
- Uses the common debugfs hook `debug_show` to print allocator bitmap state.
- Interacts with firmware negotiation logic through `ibm,architecture-vec-5` to decide whether `xive=off` can be honored.

## Risks
- Hypervisor “busy” retry loops use blocking delays; prolonged hcall backpressure can stall boot or hotplug operations.
- `xive_spapr_match()` currently returns `true` for all nodes, with a comment saying cascaded controllers are ignored; if additional controllers appear, domain matching may be broader than ideal.
- Queue sharing/unsharing for secure guests depends on correct order and page-count calculations from `xive_alloc_order(order)`.
- IRQ allocation is bitmap-based only for ranges declared in DT; malformed or incomplete ranges can break IPI allocation.
- Priority selection scans reserved ranges and keeps the last unreserved value found, effectively choosing the least favored usable priority rather than the first; changes to that policy would affect queue behavior.

## Test/build signals
- Build signals:
  - pSeries-specific init path under `xive_spapr_init()`.
  - Secure-guest codepaths build only when ultravisor support is enabled.
- Runtime signals:
  - `pr_info` announces queue size on success.
  - `pr_err` messages identify failing hcalls and malformed DT properties.
  - Debugfs bitmap output from `xive_spapr_debug_show()` exposes allocator state for SMP/IPI debugging.
