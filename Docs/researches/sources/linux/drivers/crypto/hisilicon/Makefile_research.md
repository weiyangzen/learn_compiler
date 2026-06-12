# Research: sources/linux/drivers/crypto/hisilicon/Makefile

## Purpose
Acts as the directory-level Kbuild routing file for HiSilicon crypto accelerators. It maps the Kconfig symbols from `hisilicon/Kconfig` to the queue-manager object and the accelerator-specific subdirectories that should be compiled.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_HISI_HPRE) += hpre/`
- `obj-$(CONFIG_CRYPTO_DEV_HISI_SEC) += sec/`
- `obj-$(CONFIG_CRYPTO_DEV_HISI_SEC2) += sec2/`
- `obj-$(CONFIG_CRYPTO_DEV_HISI_QM) += hisi_qm.o`
- `hisi_qm-objs = qm.o sgl.o debugfs.o`
- `obj-$(CONFIG_CRYPTO_DEV_HISI_ZIP) += zip/`
- `obj-$(CONFIG_CRYPTO_DEV_HISI_TRNG) += trng/`

These are Kbuild variables rather than runtime APIs; they define composite object membership and subtree inclusion.

## Control Flow
During kernel build evaluation, Kbuild expands each `obj-$(CONFIG_...)` expression. When `CONFIG_CRYPTO_DEV_HISI_QM` is enabled, the shared queue-manager object `hisi_qm.o` is linked from `qm.o`, `sgl.o`, and `debugfs.o`. When HPRE or other accelerators are enabled, Kbuild descends into their subdirectories and evaluates their local Makefiles, which then select the concrete translation units for those drivers.

## Dependencies
- Symbol definitions in `sources/linux/drivers/crypto/hisilicon/Kconfig`.
- Source files `qm.c`, `sgl.c`, and `debugfs.c` for the common queue-manager object.
- Presence of accelerator subdirectories such as `hpre/`, `sec/`, `sec2/`, `zip/`, and `trng/`.

## Integration Points
- Bridges Kconfig selection to the concrete queue-manager implementation used by HPRE, SEC2, and ZIP.
- Ensures `debugfs.c` is linked into `hisi_qm.o`, which is important because HPRE debugfs setup calls exported helpers from that file.
- Delegates HPRE-specific object composition to `sources/linux/drivers/crypto/hisilicon/hpre/Makefile`.

## Risks
- The composite definition `hisi_qm-objs = qm.o sgl.o debugfs.o` means moving debug helpers out of the common object would require coordinated updates here and in dependent drivers.
- A renamed config symbol or source file will not fail until build time.
- This file is the only place in this subset that links `debugfs.c` into the reusable QM core, so omissions here would surface as unresolved exports elsewhere.

## Test/Build Signals
- Successful construction of `hisi_qm.o` confirms the common object list is complete.
- Enabling `CONFIG_CRYPTO_DEV_HISI_HPRE` should cause Kbuild to recurse into `hpre/` and produce `hisi_hpre.o`.
- Link-time resolution of exported QM debugfs helpers is a practical integration signal for this file’s correctness.
