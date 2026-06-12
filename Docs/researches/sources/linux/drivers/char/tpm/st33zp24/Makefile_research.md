# Research: sources/linux/drivers/char/tpm/st33zp24/Makefile
## Purpose
This Makefile builds the ST33ZP24 TPM driver family. It compiles the common TPM 1.2 core into `tpm_st33zp24.o` and exposes separate I2C and SPI frontend modules.

## Important APIs/Data Structures
- `tpm_st33zp24-objs = st33zp24.o` defines the shared core object list.
- `obj-$(CONFIG_TCG_TIS_ST33ZP24) += tpm_st33zp24.o` exposes that core to the parent build.
- `tpm_st33zp24_i2c-objs = i2c.o` and `tpm_st33zp24_spi-objs = spi.o` define the transport wrappers.

## Control Flow
When the hidden core symbol is enabled, Kbuild emits `tpm_st33zp24.o` from `st33zp24.c`. If the user enables I2C or SPI support, the matching wrapper module is also built and linked against the shared TPM core through runtime symbol references like `st33zp24_probe()` and `st33zp24_remove()`.

## Dependencies
- Depends on Kbuild and the config symbols defined in the local Kconfig.
- Assumes `st33zp24.c` exports the shared probe, remove, and PM symbols used by `i2c.c` and `spi.c`.

## Integration Points
- Nested under the parent TPM Makefile via `obj-$(CONFIG_TCG_TIS_ST33ZP24) += st33zp24/`.
- Couples directly to the symbols and exported entry points in `st33zp24.h`.

## Risks
- If the shared core object were omitted while a frontend module remained enabled, the frontend would fail to link.
- The hidden core and explicit frontend symbols must remain aligned with the parent Makefile, or the subdirectory can be entered without producing all expected artifacts.

## Test/Build Signals
- Successful module link is the primary signal: `tpm_st33zp24`, `tpm_st33zp24_i2c`, and `tpm_st33zp24_spi` must resolve their cross-file symbols.
- Building both bus variants catches most Makefile-to-symbol drift.
