# Research: sources/linux/drivers/nvme/common/Makefile

## Purpose
The NVMe common Makefile builds shared authentication and keyring modules, plus authentication KUnit tests.

## Important APIs/Data Structures
- `ccflags-y += -I$(src)` makes local headers visible.
- `obj-$(CONFIG_NVME_AUTH) += nvme-auth.o` with `nvme-auth-y += auth.o`.
- `obj-$(CONFIG_NVME_KEYRING) += nvme-keyring.o` with `nvme-keyring-y += keyring.o`.
- `obj-$(CONFIG_NVME_AUTH_KUNIT_TEST) += tests/auth_kunit.o`.

## Control Flow
There is no runtime flow. Kbuild composes common module objects based on Kconfig symbols.

## Dependencies
It depends on the common Kconfig symbols and on `auth.c`, `keyring.c`, and `tests/auth_kunit.c`.

## Integration Points
The generated `nvme-auth` and `nvme-keyring` modules export helpers used by host and target authentication paths.

## Risks
Module composition must remain aligned with exported symbols. If tests are built without `NVME_AUTH`, references to auth helpers would fail, which the Kconfig dependency prevents.

## Test/Build Signals
Signals include building `drivers/nvme/common/`, module dependency generation, and KUnit test object inclusion only when `CONFIG_NVME_AUTH_KUNIT_TEST` is enabled.
