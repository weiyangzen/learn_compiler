# Research: sources/linux/drivers/misc/mrvl_cn10k_dpi.c

## Purpose
`mrvl_cn10k_dpi.c` is a PCI PF driver for the Marvell/Cavium Octeon CN10K DPI DMA hardware. It initializes global DMA/engine registers, manages PF-to-VF mailbox queue setup/teardown requests, exposes PF tuning ioctls through a misc device, and delegates SR-IOV enablement to the PCI core helper.

## Important APIs/data structures
Key structures are `struct dpipf` for PF device state, `struct dpipf_vf` and `struct dpivf_config` for per-VF queue configuration, `struct dpi_mbox` for mailbox work and register pointers, and `struct dpi_mbox_message` for two-word PF/VF messages. User ABI comes from `<uapi/misc/mrvl_cn10k_dpi.h>` and is handled by `DPI_MPS_MRRS_CFG` and `DPI_ENGINE_CFG` ioctls. Hardware access is through `dpi_reg_read()` and `dpi_reg_write()` wrappers around MMIO.

## Control flow
Probe allocates PF state, enables PCI, maps MMIO BARs, calls `dpi_init()` for global engine/DMA/EBUS defaults, creates per-VF mailbox work structures, allocates MSI-X vectors, requests the mailbox IRQ, registers a misc device, and sets driver data. When VFs interrupt the PF mailbox vector, `dpi_mbox_intr_handler()` schedules per-VF work. `dpi_pfvf_mbox_work()` reads the mailbox message, validates the VF ID, calls `queue_config()`, and writes ACK or NACK. Queue open initializes DPI queue registers; queue close resets and clears per-VF config. Remove deregisters the misc device, disables SR-IOV, destroys mailbox work, and clears hardware state.

## Dependencies
The driver depends on PCI, MSI-X, IRQs, miscdevice, user-copy helpers, bitfield helpers, and the DPI UAPI header. It assumes CN10K DPI register layouts and Cavium PCI vendor/device/subdevice IDs.

## Integration points
PF/VF coordination happens through hardware mailbox registers and `pci_num_vf()`. User space controls PF-level EBUS MPS/MRRS and engine FIFO/MOLR settings through `/dev/<KBUILD_MODNAME>`. SR-IOV configuration is exposed via `.sriov_configure = pci_sriov_configure_simple`.

## Risks
Mailbox work reads one data register as `word_l` and the paired register as `word_h`; malformed VF messages can NACK or be ignored. Queue reset polls for up to three seconds and can fail with `-EBUSY`. The misc ioctls directly rewrite hardware performance parameters, so bounds and reserved-field validation are important. Interrupt allocation requires exactly `DPI_MAX_IRQS` MSI-X vectors.

## Test/build signals
Build requires the DPI UAPI header and PCI/misc support. Runtime signals include successful PCI match, MMIO mapping, MSI-X allocation, mailbox IRQ handling, VF queue open/close ACKs, misc device registration, ioctl validation, and clean SR-IOV disable on remove.
