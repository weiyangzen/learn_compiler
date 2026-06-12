# Research: sources/linux/drivers/crypto/hisilicon/hpre/Makefile

## Purpose
Defines how the HPRE accelerator driver is linked inside the HiSilicon crypto subtree. It tells Kbuild that enabling `CONFIG_CRYPTO_DEV_HISI_HPRE` should build a composite object named `hisi_hpre.o` from the HPRE hardware-management and crypto-offload translation units.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_HISI_HPRE) += hisi_hpre.o`: enables the HPRE driver object when the Kconfig symbol is selected.
- `hisi_hpre-objs = hpre_main.o hpre_crypto.o`: declares the composite object members.

There are no runtime structures here; its contract is purely Kbuild composition.

## Control Flow
When `CONFIG_CRYPTO_DEV_HISI_HPRE=y` or `m`, Kbuild compiles `hpre_main.c` and `hpre_crypto.c` and links them together into `hisi_hpre.o`. `hpre_main.c` contributes PCI/QM/debugfs/device-management logic, while `hpre_crypto.c` contributes algorithm registration and request handling. If the symbol is disabled, this directory contributes no object.

## Dependencies
- `CONFIG_CRYPTO_DEV_HISI_HPRE` from `sources/linux/drivers/crypto/hisilicon/Kconfig`.
- Source files `hpre_main.c` and `hpre_crypto.c`.
- Their shared interface header `hpre.h`, plus the shared queue-manager object built by the parent `hisilicon/Makefile`.

## Integration Points
- This file is the point where HPRE’s control plane and crypto plane become one loadable kernel module/object.
- It relies on the parent directory Makefile to include the `hpre/` subtree and on Kconfig to pull in `CRYPTO_DEV_HISI_QM` and asymmetric crypto dependencies.
- The split strongly suggests `hpre_main.c` exports helper entry points (`hpre_create_qp()`, capability checks) that `hpre_crypto.c` consumes inside the same final object.

## Risks
- Any future source split or rename must update `hisi_hpre-objs`, otherwise the module will link incomplete behavior.
- Because the object is composite, unresolved internal dependencies may only surface at link time rather than compile time.
- This file implicitly encodes the HPRE module boundary; moving common symbols out to another object would require coordinated Makefile changes up the stack.

## Test/Build Signals
- A correct build produces `hisi_hpre.o` whenever `CONFIG_CRYPTO_DEV_HISI_HPRE` is enabled.
- Compile and link success confirms both `hpre_main.o` and `hpre_crypto.o` agree on shared types and exported symbols from `hpre.h`.
- No runtime signals originate here directly; runtime validation lives in the two source files it combines.
