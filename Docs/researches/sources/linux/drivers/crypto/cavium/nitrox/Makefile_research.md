# Research: sources/linux/drivers/crypto/cavium/nitrox/Makefile

## Purpose
- Describes how the Nitrox CNN55XX driver is assembled from its runtime components and optional features.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_NITROX_CNN55XX) += n5pf.o` defines the final module object.
- `n5pf-objs := ...` pulls together main probe logic, interrupts, software resource management, HAL, request manager, mailbox, skcipher, and AEAD support.
- Optional object lists add `nitrox_sriov.o` under `CONFIG_PCI_IOV` and `nitrox_debugfs.o` under `CONFIG_DEBUG_FS`.

## Control Flow
- Build-time only: Kbuild composes the `n5pf` module from the listed objects and optional feature fragments.

## Dependencies
- Driven by the Nitrox Kconfig symbols and optional kernel features for SR-IOV and debugfs.

## Integration Points
- Documents the intended module decomposition: HAL/ISR/lib/common crypto front-ends are all part of the PF driver image.
- The optional object lists show where SR-IOV and debugfs bolt onto the base driver.

## Risks
- Missing companion files outside this subset, such as `nitrox_main.o`, `nitrox_reqmgr.o`, `nitrox_mbx.o`, or `nitrox_skcipher.o`, would break the final link even though this file itself is simple.
- Optional features alter the final symbol set and runtime capabilities.

## Test/Build Signals
- Primary signal is successful linkage of `n5pf.o` with or without the optional feature objects.
- Kbuild output should reflect `nitrox_debugfs.o` and `nitrox_sriov.o` inclusion when those configs are enabled.
