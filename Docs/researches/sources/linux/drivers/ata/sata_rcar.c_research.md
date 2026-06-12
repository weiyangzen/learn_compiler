# Research: sources/linux/drivers/ata/sata_rcar.c

## Purpose

`sata_rcar.c` is the libata low-level platform driver for Renesas R-Car SATA controllers. It adapts several controller generations to libata by programming the controller PHY, translating ATA taskfile and DMA operations to the controller's register layout, servicing controller-specific interrupts, and handling runtime/system power transitions.

## Important APIs And Data Structures

- `struct sata_rcar_priv` stores the MMIO base, interrupt mask, and controller generation selector.
- `enum sata_rcar_type` distinguishes Gen1, Gen2, Gen3, and the `r8a7790-es1` variant with extra DIPM restrictions.
- PHY setup helpers `sata_rcar_gen1_phy_preinit()`, `sata_rcar_gen1_phy_write()`, `sata_rcar_gen1_phy_init()`, and `sata_rcar_gen2_phy_init()` encode the board bring-up sequence before libata can probe devices.
- The controller-specific `ata_port_operations` hooks replace generic SFF callbacks with `sata_rcar_tf_load()`, `sata_rcar_tf_read()`, `sata_rcar_exec_command()`, `sata_rcar_data_xfer()`, `sata_rcar_qc_prep()`, and custom BMDMA setup/start/stop/status methods.
- `sata_rcar_scr_read()` and `sata_rcar_scr_write()` expose SATA SCR registers to libata EH and link-management code.
- `sata_rcar_interrupt()` splits host interrupts into ATA completion handling and SError/hotplug handling.
- `sata_rcar_sht` advertises relaxed DMA limits: up to `ATA_MAX_PRD` entries and a boundary of `0x1fffffff`.

## Control Flow

1. `sata_rcar_probe()` enables runtime PM, allocates a one-port `ata_host`, maps registers, fills in libata port I/O addresses with `sata_rcar_setup_port()`, initializes the PHY/controller, and activates the host with `ata_host_activate()`.
2. `sata_rcar_init_controller()` selects the correct PHY initialization path by `enum sata_rcar_type`, computes the generation-specific interrupt mask, and calls `sata_rcar_init_module()` to reset the IP block and enable interrupts.
3. During normal I/O, libata calls the custom taskfile, data-transfer, and BMDMA hooks. `sata_rcar_bmdma_fill_sg()` and `sata_rcar_qc_prep()` populate the controller descriptor table, then `sata_rcar_bmdma_setup()`/`start()` launch DMA.
4. `sata_rcar_interrupt()` acknowledges the host interrupt register, dispatches ATA completions through `sata_rcar_ata_interrupt()`, and dispatches SATA error/hotplug conditions through `sata_rcar_serr_interrupt()`.
5. Reset and recovery flow goes through `sata_rcar_softreset()`, `sata_rcar_bus_softreset()`, and `sata_rcar_wait_after_reset()`, which adapt libata reset expectations to the controller's register model.
6. PM paths `sata_rcar_suspend()`, `sata_rcar_resume()`, and `sata_rcar_restore()` coordinate runtime PM state with libata host suspend/resume and controller reinitialization.

## Dependencies

- Depends on libata core and SFF/BMDMA infrastructure from `<linux/libata.h>`.
- Uses OF matching via `sata_rcar_match[]` and `of_device_get_match_data()` for generation selection.
- Uses runtime PM APIs from `<linux/pm_runtime.h>` and platform-driver infrastructure from `<linux/platform_device.h>`.
- Relies on MMIO register accessors and SATA error constants/macros from the ATA core.

## Integration Points

- Integrates with the device tree through `compatible` strings such as `renesas,sata-r8a7779`, `renesas,sata-r8a7790`, and Gen3 compatibles.
- Exposes one libata port and hands command execution, error handling, and SCSI exposure upward through libata.
- PM callbacks are wired through `dev_pm_ops`, so suspend/resume behavior is shared with generic device PM and libata host PM.
- Gen1/Gen2 PHY programming is fully embedded here; board support depends on this driver doing the right sequence before probe.

## Risks

- The PHY programming paths are entirely register-sequence driven; small ordering mistakes can leave the link dead with little diagnostic context.
- The controller uses custom FIFO and 16-bit replicated data accessors, so data-transfer bugs would be controller-specific and may not reproduce on generic libata hosts.
- Gen3 resume behavior differs from earlier generations, increasing PM regression risk.
- Hotplug/error handling hinges on correct SError interpretation and whether to freeze or abort, which directly affects recovery robustness.

## Test/Build Signals

- Built when the R-Car SATA platform driver is enabled in the kernel ATA stack.
- Good validation signals are successful platform probe, SATA link detection, DMA I/O, suspend/resume, and hotplug/error recovery logs from libata.
- Configuration coverage should include at least one Gen1/Gen2 platform and one Gen3 platform because PHY and resume paths differ materially.
