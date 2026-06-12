# Research: sources/linux/drivers/mtd/nand/raw/denali.c

## Purpose

This file is the shared Denali raw NAND controller core used by platform-specific front ends. It implements register/host access, interrupt synchronization, chip initialization, NAND operation execution, page/OOB read/write paths, DMA and PIO transfers, Denali ECC handling, timing setup, OOB layout, multi-device fixups, and exported entry points for DT and PCI wrappers.

## Important APIs/Data Structures

- Exported APIs are `denali_calc_ecc_bytes`, `denali_init`, `denali_chip_init`, and `denali_remove`.
- `struct denali_controller` and `struct denali_chip` are declared in `denali.h` and consumed throughout this file.
- Host accessors are selected between direct addressing and indexed addressing through `denali_direct_read/write` and `denali_indexed_read/write`.
- IRQ helpers include `denali_isr`, `denali_reset_irq`, `denali_wait_for_irq`, `denali_enable_irq`, and `denali_disable_irq`.
- NAND hooks are in `denali_controller_ops`: `attach_chip`, `exec_op`, and `setup_interface`.
- ECC/page callbacks installed by `denali_chip_init` include `denali_read_page`, `denali_write_page`, raw page/OOB callbacks, and OOB-only callbacks.

## Control Flow

`denali_init` initializes the generic NAND controller, completion, spinlock, and chip list; reads or accepts the IP revision; derives bank count from `FEATURES`; enables DMA when hardware features and DMA mask allow it; chooses 32-bit or 64-bit DMA setup; selects indexed or direct host access; programs OOB skip, spare transfer, ready/busy pin, ECC enable, spare marker, and write-protect registers; clears interrupts; requests the shared IRQ; and globally enables interrupts.

Front ends allocate/fill `struct denali_chip` and call `denali_chip_init`. That function validates bank assignments across the new chip and already-registered chips, sets MTD parent/name, advertises DMA alignment when available, defaults raw NAND options and on-host interleaved ECC callbacks, installs OOB layout, scans the chip, registers the MTD, and links the chip to the controller list.

During operations, `denali_exec_op` selects the target bank, clears IRQ state, and emits command/address/data/wait instructions through the MAP11 host data/command interface. Page transfers call `denali_page_xfer`, which selects the active target and uses DMA if available or PIO otherwise. DMA setup writes Denali-specific command sequences through the host interface and waits for `INTR__DMA_CMD_COMP`; PIO reads/writes stream words through MAP01 and wait for page-transfer/program interrupts.

Read-page completion performs Denali ECC fixup. Newer hardware may report maximum corrected bits or uncorrectable flags through `ECC_COR_INFO`; older paths walk `ECC_ERROR_ADDRESS` and `ERR_CORRECTION_INFO`, patch data bytes, then wait for `INTR__ECC_TRANSACTION_DONE`. Potentially erased uncorrectable sectors are checked using OOB ECC bytes. Raw payload/OOB paths manually walk ECC-interleaved page layout around `oob_skip_bytes`.

## Dependencies

The file depends on raw NAND/MTD APIs, `denali.h` register definitions, DMA mapping, interrupt handling, completions/spinlocks, MMIO accessors, bitfield helpers, and generic NAND ECC selection/correction helpers. It expects platform-specific files to provide register/host mappings, IRQ, clocks where available, ECC caps, revision overrides, capability flags, and chip bank mappings.

## Integration Points

- Provides the common implementation used by `denali_dt.c` and `denali_pci.c`.
- Exports symbols for front-end modules or linked objects.
- Integrates with MTD through `nand_scan`, `mtd_device_register`, `mtd_device_unregister`, `nand_cleanup`, and `mtd_set_ooblayout`.
- Uses `nand_ecc_choose_conf` with front-end-supplied `nand_ecc_caps`.
- Honors platform capability flags `DENALI_CAP_HW_ECC_FIXUP` and `DENALI_CAP_DMA_64BIT`.

## Risks

- ECC handling differs by IP generation; using the wrong capability flag changes whether errors are fixed from hardware summary registers or detailed correction registers.
- Raw layout reconstruction depends on `oob_skip_bytes`, ECC step/bytes, and interleaved placement; bad values can shift bad-block markers or ECC bytes.
- DMA command setup is hardware-specific and relies on register/host-interface ordering, including readback after enabling DMA to avoid AXI races.
- `denali_multidev_fixup` mutates NAND/MTD geometry when two devices are connected in parallel; this can affect all upper-layer sizing and ECC assumptions.
- Timing setup requires valid core and bus clock rates; otherwise the chip falls back to `NAND_KEEP_TIMINGS`.

## Test/Build Signals

- Build coverage requires the Denali front-end files, raw NAND/MTD, DMA mapping, IRQ, and bitfield helpers.
- Init signals include valid `FEATURES`, bank count, DMA mask outcome, host access mode selection, IRQ request, and enabled global interrupts.
- Chip-init signals include bank assignment validation, ECC configuration, NAND scan, MTD registration, and OOB layout.
- Runtime tests should cover exec-op command sequences, DMA and PIO page transfers, raw OOB/page access, corrected/uncorrectable ECC paths, erased page checks, multi-bank selection, and remove cleanup.
