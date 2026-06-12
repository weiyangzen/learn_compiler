# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/pci.c

## Purpose

This file implements PCI bus discovery and teardown for MT7915/MT7916 PCI devices, including the companion HIF2 device used by dual-HIF hardware. It enables PCI resources, maps BARs, creates the MMIO-backed `mt7915_dev`, initializes WED or IRQ vectors, requests interrupts, enables PCIe interrupt gates, registers the wireless device, and unregisters or releases resources on removal.

## Important APIs/Data Structures

- `mt7915_pci_device_table` matches primary WLAN devices `0x7915` and `0x7906`.
- `mt7915_hif_device_table` matches HIF2 companion devices `0x7916` and `0x790a`.
- `static LIST_HEAD(hif_list)`, `hif_lock`, and `hif_idx` coordinate discovery of companion HIF2 functions across probe calls.
- `struct mt7915_hif` stores the companion device, mapped registers, IRQ, list node, and recognition index.
- `mt7915_pci_probe()` is shared by both the main and HIF drivers; it branches early to `mt7915_pci_hif2_probe()` for companion device IDs.
- Exported `struct pci_driver mt7915_hif_driver` and `struct pci_driver mt7915_pci_driver` are registered by `mmio.c` module init.
- `MODULE_DEVICE_TABLE()` and `MODULE_FIRMWARE()` advertise supported PCI IDs and required MT7915/MT7916 firmware blobs.

## Control Flow

- Probe first enables the PCI device with managed helpers, maps BAR 0, sets bus mastering, applies a 32-bit DMA mask, and disables ASPM through mt76.
- Companion HIF2 IDs allocate an `mt7915_hif`, record BAR/IRQ, add it to `hif_list` under `hif_lock`, and store it as PCI driver data. They do not create a full mt76 wireless device.
- Primary devices call `mt7915_mmio_probe()` to allocate and initialize the MMIO-backed driver object, reset WFSYS, and try to associate a HIF2 companion through recognition IDs written/read at `MT_PCIE_RECOG_ID`.
- WED setup is attempted through `mt7915_mmio_wed_init()`. If WED is inactive, the driver allocates one normal PCI IRQ vector and uses `pdev->irq`; if WED attaches, it supplies the IRQ and DMA device.
- The main IRQ is requested with `mt7915_irq_handler`, PCIe MAC interrupt enable is written, and if HIF2 exists the driver enables and requests the HIF2 interrupt as a shared secondary IRQ.
- Successful probe ends in `mt7915_register_device()`. Cleanup paths detach WED or free IRQ vectors, release HIF2 references, free IRQs, and free the mt76 device depending on where failure occurred.
- Removal of HIF2 removes its list entry. Removal of the primary device drops the HIF2 device reference and calls `mt7915_unregister_device()`.

## Dependencies

- Linux PCI APIs provide managed enable/map helpers, DMA mask setup, IRQ vector allocation, PCI ID matching, driver registration, and device reference management.
- `mt7915.h` supplies `struct mt7915_hif`, MMIO probe, reset, WED init, IRQ handler, register/unregister APIs, firmware names, and driver externs.
- `mac.h` and `../trace.h` are included for register/mac helpers and tracing dependencies used by the broader driver path.
- mt76 PCI helpers provide ASPM handling, device freeing, and mt76 device state used after `mt7915_mmio_probe()`.
- Optional WED state is checked through `mtk_wed_device_active()` and detached with `mtk_wed_device_detach()` on failure.

## Integration Points

- `mmio.c` registers `mt7915_hif_driver` before `mt7915_pci_driver`, allowing companion HIF2 entries to be available when the primary device probes.
- `mt7915_mmio_probe()` creates the `mt7915_dev` that `pci.c` stores indirectly through `pci_set_drvdata()` performed by mt76 allocation and later retrieves through `pci_get_drvdata()`.
- `mt7915_mmio_wed_init()` is the boundary between PCI resource discovery and optional WED offload setup.
- `mt7915_irq_handler()` from `mmio.c` is shared by the main and HIF2 interrupt requests.
- Firmware declarations here align with firmware selection in `mcu.c` and constants in `mt7915.h`.

## Risks

- HIF2 pairing relies on a global list, a monotonically increasing recognition index, and register handshakes. Probe ordering or stale list entries can prevent dual-HIF association.
- The cleanup labels mix WED-attached and normal PCI IRQ-vector paths. Wrongly freeing IRQ vectors while WED is active, or failing to detach WED, can leave inconsistent bus resources.
- HIF2 device references are manually acquired with `get_device()` and released through `put_device()` / `mt7915_put_hif2()`. Missing a release leaks the companion device; releasing too early invalidates IRQ/register access.
- The main probe calls `mt7915_pci_init_hif2()` before and inside the non-WED path. Changes around WED fallback should preserve the intended HIF2 discovery behavior.
- Interrupt master-enable register names differ for MT7915 versus later chips. The code already branches for PCIe1 MAC interrupt enable; new variants must follow the same care.

## Test/Build Signals

- Build signal: both PCI driver objects must link with module init in `mmio.c`, and firmware name macros must resolve from `mt7915.h`.
- Probe signal: primary IDs `0x7915`/`0x7906` should allocate MMIO state, request IRQs, enable PCIe interrupts, and reach `mt7915_register_device()`.
- HIF2 signal: companion IDs `0x7916`/`0x790a` should appear in `hif_list`, be matched by recognition ID, and receive a secondary IRQ request on dual-HIF systems.
- WED signal: with WED active, IRQ selection and DMA device should come from WED; without WED, normal `pci_alloc_irq_vectors()` and `pdev->irq` should be used.
- Removal signal: primary removal should unregister the device and drop HIF2 references; companion removal should remove only the HIF list entry.
