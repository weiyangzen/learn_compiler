# Research: sources/linux/drivers/vfio/pci/qat/main.c

## Purpose
This file implements VFIO PCI live migration for Intel QAT virtual functions. It wraps QAT PF migration services in VFIO migration state transitions and exposes save/restore anon-inode files to userspace.

## Important APIs/Data Structures
- `struct qat_vf_core_device` embeds `vfio_pci_core_device`, a QAT migration device handle, state mutex, current VFIO migration state, and active migration files.
- `struct qat_vf_migration_file` tracks anon-inode file, file lock, disabled state, owning VFIO device, and filled byte count.
- `qat_vf_pci_mig_ops` implements VFIO migration set/get/data-size.
- Save and restore file ops support read, write, release, and pre-copy info ioctl on save files.

## Control Flow
Init installs migration flags, initializes VFIO PCI core, creates and initializes a `qat_mig_dev` for the VF id under the physical function, and stores it in the device. Open enables VFIO PCI core and calls `qat_vfmig_open()`. State transitions use `vfio_mig_get_next_state()` and `qat_vf_pci_step_device_state()`: P2P states suspend/resume QAT, pre-copy saves setup data, stop-copy saves full VF state, resume allocates a write-only file and later loads device state, and cleanup transitions disable files. Restore writes copy data into the QAT migration buffer and repeatedly call `qat_vfmig_load_setup()` until enough setup data is present.

## Dependencies
The file depends on VFIO PCI core, anon-inode/file APIs, user copy helpers, PCI SR-IOV helpers, and the QAT migration API in `linux/qat/qat_mig_dev.h` (`qat_vfmig_*`).

## Integration Points
The PCI driver matches Intel QAT GEN4/GEN5/GEN6 VF IDs through VFIO driver override. It imports the `CRYPTO_QAT` namespace and delegates device-specific migration serialization/compatibility checks to the QAT PF migration backend.

## Risks
QAT cannot stop only P2P DMA, so the driver fully suspends the device in P2P states. The migration buffer size is fixed by the QAT backend, so writes beyond `state_size` fail. File disablement must happen on close, reset, and cleanup arcs to prevent stale userspace file access. State is serialized by `state_mutex`; file contents by each file lock.

## Test/Build Signals
Build signals include supported QAT config symbols and `CRYPTO_QAT` namespace availability. Runtime signals include successful `qat_vfmig_create/init/open`, pre-copy setup reads and ioctl `initial_bytes`, stop-copy state reads, restore setup compatibility checks, final `qat_vfmig_load_state()`, and AER reset cleanup.
