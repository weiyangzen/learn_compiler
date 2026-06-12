# Research: sources/linux/drivers/dma/idxd/device.c

## Purpose
This file contains the core IDXD device and work-queue control logic after PCI discovery. It owns command submission, device enable/disable/reset, EVL setup, WQ configuration programming, portal/IRQ/resource management, DMA descriptor flushing, and the `idxd` and per-WQ enable/disable helper interfaces used by higher-level subdrivers.

## Important APIs/data structures
- Device command/control APIs: `idxd_device_init_reset`, `idxd_device_enable`, `idxd_device_disable`, `idxd_device_reset`, `idxd_device_drain_pasid`, `idxd_device_request_int_handle`, `idxd_device_release_int_handle`, `idxd_device_clear_state`, `idxd_device_config`, `idxd_device_load_config`.
- WQ lifecycle APIs: `idxd_wq_alloc_resources`, `idxd_wq_free_resources`, `idxd_wq_enable`, `idxd_wq_disable`, `idxd_wq_drain`, `idxd_wq_reset`, `idxd_wq_map_portal`, `idxd_wq_unmap_portal`, `idxd_wq_set_pasid`, `idxd_wq_disable_pasid`, `idxd_wq_init_percpu_ref`, `idxd_wq_quiesce`, `idxd_wq_request_irq`, `idxd_wq_free_irq`, `idxd_wq_flush_descs`, `idxd_drv_enable_wq`, `idxd_drv_disable_wq`.
- EVL helpers: `idxd_device_evl_setup`, `idxd_device_evl_free`.
- Internal config writers/loaders: `idxd_group_config_write`, `idxd_groups_config_write`, `idxd_wq_config_write`, `idxd_wqs_config_write`, `idxd_group_flags_setup`, `idxd_engines_setup`, `idxd_wqs_setup`, `idxd_group_load_config`, `idxd_wq_load_config`.
- Exported subdriver object: `struct idxd_device_driver idxd_drv`.

## Control flow
- Command execution has two modes:
  - `idxd_device_init_reset()` performs a polled reset during early probe before interrupts exist.
  - `idxd_cmd_exec()` serializes later commands with `cmd_lock`, waits for no command in flight, submits an interrupt-requesting command, sleeps on a completion, then records final command status.
- Device configuration path `idxd_device_config()` runs under `dev_lock`, validates WQ and engine assignments, computes group flags, writes WQ config tables, then writes group tables.
- WQ enable flow in `idxd_drv_enable_wq()` is the key integration path for both DMAEngine and userspace subdrivers:
  - validate device state, group attachment, driver name, and shared-WQ threshold/SVA support
  - program PASID if needed
  - write global device config
  - enable the WQ via device command
  - map portal MMIO
  - request WQ completion IRQ and optional interrupt handle
  - allocate descriptor/completion resources for kernel WQs
  - initialize the percpu ref used for quiesce/teardown
- WQ disable flow reverses that sequence: unmap portal, drain WQ, free IRQ, reset WQ, free resources, and tear down the percpu ref.
- `idxd_device_drv_probe()` is the main “device subdriver” probe invoked after PCI probe has created config devices: it ensures the device is disabled, writes configuration, re-enables user interrupts when a system PASID exists, sets up EVL, enables the device, and registers the global DMAEngine device without channels.
- `idxd_device_drv_remove()` releases active WQ drivers, unregisters the DMAEngine device, disables/resets the device, and frees EVL state.
- Descriptor flush path `idxd_flush_pending_descs()` moves pending llist entries into a work list, marks callbacks null to avoid use-after-unload during teardown, then completes or aborts each descriptor via `idxd_dma_complete_txd()`.

## Dependencies
- Register definitions from `registers.h`.
- Common types and helper contracts from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).
- Completion handling from [dma.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/dma.c).
- Interrupt-thread entry points declared in `idxd.h` but implemented in omitted `irq.c`.
- Device object creation and teardown sequencing from [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c).

## Integration points
- Exports several symbols in namespace `"IDXD"` for other kernel consumers and subdrivers.
- Serves both the kernel DMAEngine subdriver in [dma.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/dma.c) and the userspace cdev subdriver in [cdev.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/cdev.c).
- Uses the custom `dsa` bus and device types created in [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c).

## Risks
- Configuration and teardown are highly stateful; incorrect ordering around PASID, interrupts, or portal mapping can leave hardware enabled with stale permissions.
- `client_count` is a plain integer, not atomic; correctness depends on higher-level locking/refcount discipline.
- Read-only configuration support is limited: `idxd_wq_load_config()` rejects shared or PASID-enabled WQs in RO mode.
- Teardown intentionally drops callbacks on stuck descriptors to avoid executing code from unloaded modules, which is safe but can hide client cleanup expectations.

## Test/build signals
- Exported symbol visibility and namespace correctness are build-time signals.
- Runtime validation includes successful device enable/disable commands, WQ driver binding, portal mapping, IRQ allocation, coherent completion memory allocation, and clean WQ quiesce/flush during unload.
