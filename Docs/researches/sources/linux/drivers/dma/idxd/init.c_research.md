# Research: sources/linux/drivers/dma/idxd/init.c

## Purpose
This file is the top-level PCI probe/init/orchestration layer for the IDXD subsystem. It defines supported PCI ids and device-type metadata, allocates/configures `idxd_device` objects, sets up config-device hierarchies, enables PASID/SVA and interrupts, handles FLR/reset recovery, registers the PCI driver and subdrivers, and coordinates module-wide init/exit.

## Important APIs/data structures
- Module parameters and globals: `sva`, `tc_override`, `support_enqcmd`, `idxd_ida`.
- Device metadata table: `idxd_driver_data[]`.
- PCI/device entry points: `idxd_pci_probe_alloc`, `idxd_pci_probe`, `idxd_remove`, `idxd_shutdown`.
- Internal setup helpers: `idxd_setup_interrupts`, `idxd_cleanup_interrupts`, `idxd_setup_wqs`, `idxd_setup_engines`, `idxd_setup_groups`, `idxd_setup_internals`, `idxd_read_caps`, `idxd_read_table_offsets`, `idxd_alloc`, `idxd_probe`, `idxd_cleanup`.
- PASID helpers: `idxd_enable_system_pasid`, `idxd_disable_system_pasid`.
- FLR support: `idxd_device_config_save`, `idxd_device_config_restore`, `idxd_reset_prepare`, `idxd_reset_done`.
- Exported helper: `multi_u64_to_bmap()` and `idxd_wqs_quiesce()`.
- Module lifecycle: `idxd_init_module`, `idxd_exit_module`.

## Control flow
- Module init first checks CPU features (`MOVDIR64B`, warns on missing `ENQCMD`), then registers the `idxd`, `dmaengine`, and `user` subdrivers on the custom bus, registers cdev majors, initializes debugfs, and finally registers the PCI driver.
- `idxd_pci_probe_alloc()` is the main bring-up path:
  - enable PCI
  - optionally allocate a fresh `idxd_device`
  - map BAR0 and set a 64-bit DMA mask
  - set PCI master and attach driver data
  - read version, run `idxd_probe()`, optionally apply device defaults, register config devices, and add per-device debugfs
  - on FLR recovery (`alloc_idxd == false`), skip object reallocation and instead rebuild interrupts in place
- `idxd_probe()` performs the hardware/software initialization sequence:
  - reset device in polling mode
  - optionally allocate/attach a system PASID when SVA is enabled
  - read capability and table-offset registers
  - allocate WQ/engine/group/config-device objects and EVL/workqueue infrastructure
  - load config from hardware for read-only devices
  - allocate MSI-X interrupts
  - query char-device major and initialize perfmon
- The config-device creation helpers allocate one `idxd_wq`, `idxd_engine`, and `idxd_group` object per hardware slot, initialize `conf_dev` objects on the `dsa` bus, and set defaults like queue limits and traffic-class state.
- FLR flow:
  - `idxd_reset_prepare()` snapshots current config and PCI state.
  - `idxd_reset_done()` restores PCI state, temporarily unbinds the device driver, reprobes hardware in-place, restores software config, reconfigures the device, rebinds the device driver, and rebinds enabled user WQs.
- Remove/shutdown: unregister config devices, stop the device, remove debugfs/perfmon/interrupts, unmap BARs, disable PASID if active, and disable PCI.

## Dependencies
- Common structures/prototypes from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).
- Device-control logic from [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c).
- Build-time linked helpers from [cdev.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/cdev.c), [debugfs.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/debugfs.c), [defaults.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/defaults.c), [dma.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/dma.c), and [bus.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/bus.c).
- Also depends on omitted `irq.c`, `sysfs.c`, `submit.c`, and optional perfmon code via prototypes/macros in [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Integration points
- Central integration hub for the whole IDXD stack.
- The `idxd_driver_data` table selects per-family behaviors such as completion-record size, alignment, EVL layout, security posture, and optional default loader.
- Connects PCI discovery to the custom `dsa` bus device model used by `idxd`, `dmaengine`, `user`, and compatibility subdrivers.

## Risks
- Error unwinding is deep and spans PCI, PASID, interrupts, config devices, perfmon, and debugfs; regressions are likely if order is changed.
- FLR recovery currently only rebinds user WQs after restore; kernel WQ restore is explicitly not supported in this file.
- System PASID enablement depends on IOMMU domain semantics; failures degrade in-kernel DMA/PASID support but do not necessarily abort probe.
- The init path assumes CPU feature gating is sufficient to determine whether the device is useful.

## Test/build signals
- Module init success requires bus-subdriver registration, cdev registration, debugfs init, and PCI driver registration.
- Probe success is signaled by `"Intel(R) Accelerator Device (v%x)"` plus successful config-device registration and MSI-X setup.
- FLR/reset handlers provide explicit recovery coverage signals if exercised on hardware.
