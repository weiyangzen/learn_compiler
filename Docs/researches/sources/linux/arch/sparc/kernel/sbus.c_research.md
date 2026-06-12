# Research: sources/linux/arch/sparc/kernel/sbus.c

## Purpose
This file implements UltraSPARC SBUS controller support. It configures SBUS64 DVMA settings per device, maps SBUS INOs to Linux IRQs, sets up SYSIO IOMMU and streaming-buffer state, and installs ECC/SBUS error handlers during boot.

## Important APIs/Data Structures
- Device helper: `sbus_set_sbus64()`.
- IRQ logic: `sbus_build_irq()`, `sysio_irq_offsets`, `sysio_imap_to_iclr()`.
- Error handlers: `sysio_ue_handler()`, `sysio_ce_handler()`, `sysio_sbus_error_handler()`, `sysio_register_error_handlers()`.
- Boot initialization: `sbus_iommu_init()`, `sbus_init()`.
- Core runtime structures attached to devices: `struct iommu` and `struct strbuf`.

## Control Flow
`sbus_set_sbus64()` finds the device slot from OF `reg`, computes a slot-specific config register, and enables extended transfer mode and burst capabilities. `sbus_build_irq()` translates INOs into IMAP and ICLR addresses, handling the SYSIO inconsistency where external slots share IMAPs but have per-level ICLRs. The three error handlers read AFSR/AFAR pairs, clear primary and secondary error bits, decode and print the fault, and return `IRQ_HANDLED`. `sysio_register_error_handlers()` allocates IRQs for UE, CE, and SBUS error INOs, requests handlers, then enables ECC checking and SBUS error interrupts in controller registers. `sbus_iommu_init()` allocates `iommu` and `strbuf` objects, maps controller register bases, initializes the IOMMU page table and streaming buffer, clears diagnostic state, enables DVMA arbitration, optionally hooks Starfire-specific behavior, and finally registers error handlers. `sbus_init()` walks OF SBUS nodes at subsys-init time and propagates initialized archdata.

## Dependencies
- OF/platform-device discovery and NUMA annotations.
- IOMMU helpers from `iommu_common.h`.
- UPA register access, Starfire hooks, and PROM hard-stop behavior.
- Generic interrupt registration through `request_irq()`.

## Integration Points
`prom_irqtrans.c` handles OF-side SBUS IRQ translation, while this file handles runtime IRQ and DMA-controller bring-up. Device drivers rely on `dev->archdata.iommu`/`stc` initialized here, and SBUS64-capable devices use `sbus_set_sbus64()` to enable wider DVMA transactions.

## Risks
The file is packed with hard-coded SYSIO offsets and assumes correct OF `reg`/`portid` properties. Initialization failures often call `prom_halt()`, so malformed firmware or IRQ allocation failure is fatal. Error handlers currently log faults but do not attempt aggressive recovery, so correctness depends on hardware reliability and upper-layer diagnostics.

## Test/Build Signals
`subsys_initcall(sbus_init)` is the key build/run signal. Successful boot-time logs for SYSIO port IDs and absence of PROM halts indicate bring-up worked. Runtime signals include functioning SBUS DMA, registered UE/CE/SBUS error IRQs, and useful fault logs if hardware reports errors.
