# Research: sources/linux/drivers/base/regmap/regmap-irq.c

## Purpose

This file implements a generic IRQ controller layer on top of regmap-backed devices. It turns status, mask, wake, acknowledge, and trigger-type registers into a Linux `irq_domain` with nested IRQ handling, optional runtime PM, and optional managed-resource wrappers.

## Important APIs and Data Structures

- `struct regmap_irq_chip_data`: runtime state for one IRQ controller instance, including buffers for status, masks, wake state, trigger configuration, optional main-status fanout, and the created `irq_domain`.
- Static chip template: `regmap_irq_chip`
- Key exported APIs:
  - `regmap_add_irq_chip_fwnode()`
  - `regmap_add_irq_chip()`
  - `regmap_del_irq_chip()`
  - `devm_regmap_add_irq_chip_fwnode()`
  - `devm_regmap_add_irq_chip()`
  - `devm_regmap_del_irq_chip()`
  - `regmap_irq_get_irq_reg_linear()`
  - `regmap_irq_set_type_config_simple()`
  - `regmap_irq_chip_get_base()`
  - `regmap_irq_get_virq()`
  - `regmap_irq_get_domain()`
- Internal flow helpers:
  - `regmap_irq_sync_unlock()`
  - `read_irq_data()`
  - `read_sub_irq_data()`
  - `regmap_irq_thread()`
  - `regmap_irq_create_domain()`

## Control Flow

Setup starts in `regmap_add_irq_chip_fwnode()`. The function validates the chip description, allocates `regmap_irq_chip_data`, sizes all required state buffers, chooses a register-address mapping callback, computes default masks from the per-IRQ descriptors, then programs hardware into an initially masked state. Optional wake registers, trigger-type shadow buffers, configuration register matrices, and level-trigger history buffers are also initialized here.

If the chip requests initial acknowledgement of masked interrupts, setup reads status registers, applies optional inversion, and acknowledges masked bits before the IRQ is exposed. For level-triggered chips, initial status is captured into `prev_status_buf`.

Next, the code creates an `irq_domain`, maps Linux virtual IRQs through `regmap_irq_map()`, and registers a threaded parent IRQ handler with `request_threaded_irq(..., IRQF_ONESHOT, ...)`.

At runtime, Linux IRQ core calls the nested `irq_chip` methods:

- `irq_bus_lock` takes the per-chip mutex.
- `irq_enable`, `irq_disable`, and `irq_set_wake` update shadow mask and wake buffers.
- `irq_set_type` updates shadow type/config buffers through chip callbacks.
- `irq_bus_sync_unlock` flushes those shadow buffers to hardware, optionally resumes the device with runtime PM, optionally clears status on unmask, syncs masks and wake bits, writes trigger configuration registers, propagates wake-count changes to the parent IRQ, and drops the mutex.

When the parent IRQ fires, `regmap_irq_thread()` optionally runs chip pre-hooks, runtime-resumes the device, reads status through one of three paths, applies level-edge collapsing if requested, masks out disabled interrupts, acknowledges active bits when needed, then dispatches matching child interrupts with `handle_nested_irq()`.

Status reading is a major control point:

- `no_status` chips synthesize all bits active.
- Chips with `num_main_regs` first read main status registers and then read only active sub-status registers.
- Linear layouts can use `regmap_bulk_read()`.
- Everything else falls back to per-register `regmap_read()`.

Teardown frees the parent IRQ, disposes all child IRQ mappings, removes the domain, destroys the lock, and frees every auxiliary buffer.

## Dependencies

- Linux IRQ core, IRQ domains, threaded IRQ support, lockdep, and runtime PM.
- Regmap core read, write, update-bits, and bulk-read APIs.
- Driver-provided `struct regmap_irq_chip` and `struct regmap_irq` descriptions from the public regmap IRQ API.

## Integration Points

- Bridges a regmap device into Linux IRQ infrastructure as a nested IRQ controller.
- Supports driver-specific behavior through callbacks such as:
  - `handle_mask_sync`
  - `set_type_config`
  - `handle_pre_irq`
  - `handle_post_irq`
  - custom `get_irq_reg`
- Uses `dev_fwnode(map->dev)` by default when a driver does not supply a firmware node explicitly.
- Provides both manual and devm-managed lifetime models.

## Risks

- The setup and sync paths are configuration-sensitive; incompatible chip flags are rejected, but subtle descriptor mistakes can still route masks or status bits to the wrong register.
- Runtime PM failures are logged but do not fully unwind intermediate state changes, so misbehaving devices can leave software and hardware state out of sync.
- `no_status`, `status_invert`, `status_is_level`, and `type_in_mask` alter semantics significantly; combining them incorrectly in a chip description can create storms or missed IRQs.
- The implementation assumes drivers restore controller-related registers across suspend and resume if hardware loses context.
- Error handling during setup frees local state but leaves a commented caveat around domain disposal in one failure path, indicating that partial domain creation had historically awkward cleanup constraints.

## Test and Build Signals

- No KUnit coverage exists in this file despite its complexity.
- Build validation mainly checks API shape and symbol linkage.
- Runtime signal quality depends on real interrupt-capable regmap devices, especially for main-status fanout, wake handling, runtime PM, and custom type-configuration callbacks.
