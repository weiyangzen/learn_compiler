# Research: sources/linux/arch/powerpc/sysdev/xive/native.c

## Purpose
This file implements the PowerNV/OPAL-backed XIVE backend. It translates the generic core callbacks in `common.c` into OPAL firmware operations for IRQ sources, EQ queues, virtual processors, CPU pool contexts, provisioning pages, and synchronization.

## Important APIs/data structures
- Backend-global state:
  - `xive_queue_shift`
  - provisioning metadata: `xive_provision_size`, `xive_provision_chips`, `xive_provision_chip_count`, `xive_provision_cache`
  - VP pool base: `xive_pool_vps`
  - capability flags: `xive_has_single_esc`, `xive_has_save_restore`
- Exported backend helpers:
  - `xive_native_populate_irq_data()`
  - `xive_native_configure_irq()`
  - `xive_native_configure_queue()`
  - `xive_native_disable_queue()`
  - `xive_native_alloc_irq_on_chip()`
  - `xive_native_free_irq()`
  - `xive_native_sync_source()`
  - `xive_native_sync_queue()`
  - VP state helpers such as `xive_native_alloc_vp_block()`, `xive_native_enable_vp()`, `xive_native_get_queue_info()`, `xive_native_get_vp_state()`
- `xive_native_ops`: the concrete `struct xive_ops` instance registered with the core.
- External firmware API dependencies:
  - `opal_xive_get_irq_info`
  - `opal_xive_set_irq_config`
  - `opal_xive_get_queue_info`
  - `opal_xive_set_queue_info`
  - `opal_xive_alloc_vp_block`
  - `opal_xive_set_vp_info`
  - `opal_xive_sync`
  - `opal_xive_reset`

## Control flow
- Initialization:
  - `xive_native_init()` finds the `"ibm,opal-xive-pe"` node, maps the HV TIMA window, reads supported priorities and EQ sizes, records KVM TIMA mappings, parses optional provisioning metadata, switches firmware to exploitation mode, allocates pool VPs, and calls `xive_core_init()` with `xive_native_ops`.
- IRQ source setup:
  - `xive_native_populate_irq_data()` queries OPAL for flags/pages/shift, fills `struct xive_irq_data`, and maps EOI/trigger ESB pages.
  - `xive_native_configure_irq()` loops on `OPAL_BUSY` until `opal_xive_set_irq_config()` succeeds or fails.
- Queue setup:
  - `xive_native_setup_queue()` allocates a queue page then delegates to `xive_native_configure_queue()`.
  - `xive_native_configure_queue()` queries queue metadata, initializes ring fields, enables escalation when requested, programs queue state into firmware, and only then publishes `q->qpage` after a write barrier.
  - `xive_native_cleanup_queue()` disables the queue in firmware and frees the queue page.
- CPU context:
  - `xive_native_prepare_cpu()` records `chip_id` from topology.
  - `xive_native_setup_cpu()` enables a pool VP for the CPU, reads its CAM value, and pushes the context into TIMA HV pool registers.
  - `xive_native_teardown_cpu()` pulls and disables that pool VP.
- IPI handling:
  - `xive_native_get_ipi()` allocates a hardware interrupt on the CPU’s chip through OPAL.
  - `xive_native_put_ipi()` frees it back to firmware.
- VP/provisioning support:
  - `xive_parse_provisioning()` reads provision-page size and donor-chip arrays from device tree and creates a dedicated slab cache.
  - `xive_native_alloc_vp_block()` loops until OPAL grants a VP block, satisfying `OPAL_XIVE_PROVISIONING` by calling `xive_native_provision_pages()`.
  - Remaining exported VP helpers enable/disable/query VPs and queue state for KVM-style consumers.

## Dependencies
- OPAL firmware and PowerNV platform glue: `asm/opal.h`, `machine_arch_initcall(powernv, ...)`, `opal_check_token()`.
- Generic XIVE core via `xive_core_init()` and `xive_queue_page_alloc()`.
- PowerPC MMIO/TIMA register definitions from `asm/xive-regs.h`.
- KVM integration via `kvmppc_set_xive_tima()` and exported symbols consumed outside this file.
- Linux kernel support: device tree, memory management, slab caches, `kmemleak_ignore()`, delays for `OPAL_BUSY`.

## Integration points
- Provides the PowerNV backend named `"native"` to the common XIVE core.
- Exports many helpers for KVM or higher-level XIVE users to allocate/free VPs, inspect queue state, and synchronize hardware.
- Registers debugfs extension `save-restore`.
- Calls `machine_arch_initcall(powernv, xive_core_debug_init)` so core debugfs setup follows backend init on PowerNV builds.

## Risks
- Most firmware calls spin with `msleep(OPAL_BUSY_DELAY_MS)` on `OPAL_BUSY`; hangs or firmware regressions translate directly into delayed boot/CPU bringup.
- `xive_native_populate_irq_data()` maps EOI first and trigger second; failure in the second step returns `-ENOMEM` without unmapping the first mapping, so cleanup expectations matter.
- Queue publication uses an explicit `wmb()` because KVM depends on field visibility before `q->qpage`; removing or weakening that ordering would be subtle and harmful.
- Provision-page handling assumes DT metadata is accurate and that donated pages can be leaked/ignored from kmemleak safely.
- Pool VP setup is best-effort; failures log that KVM may not function, so partial initialization can still boot with degraded virtualization behavior.

## Test/build signals
- Build signals:
  - PowerNV-only init path via `xive_native_init()`.
  - Optional queue-state support checks depend on OPAL tokens at runtime.
- Runtime signals:
  - `pr_info` prints selected queue size after successful init.
  - Errors from OPAL calls use precise messages around IRQ/queue/VP operations.
  - Debugfs `save-restore` flag reflects firmware capability.
