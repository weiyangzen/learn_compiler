# Research: sources/linux/drivers/net/ethernet/intel/idpf/Kconfig

## Purpose

This file defines kernel configuration options for the Intel Infrastructure Data Path Function driver. It controls whether the IDPF driver is built and whether optional legacy single-queue support is included.

## Important APIs/Data Structures

- `config IDPF`: tristate option for the main IDPF driver module.
- Dependencies: `PCI_MSI` and `PTP_1588_CLOCK_OPTIONAL`.
- Selected libraries: `DIMLIB` and `LIBETH_XDP`.
- `config IDPF_SINGLEQ`: optional boolean for legacy single Rx/Tx queue mode.

## Control Flow

There is no C control flow. Kconfig evaluation exposes `IDPF` only when its dependencies are satisfied, and exposes `IDPF_SINGLEQ` only inside the `if IDPF` block.

## Dependencies

The driver depends on PCI MSI support and optional PTP clock support. It selects DIM support for interrupt moderation and LIBETH XDP support for XDP-related code paths.

## Integration Points

The symbols defined here are consumed by `Makefile` to decide whether to build `idpf.o` and `idpf_singleq_txrx.o`. C code also uses `CONFIG_IDPF_SINGLEQ` through `IS_ENABLED()` to decide queue-model behavior.

## Risks

The help text for `IDPF_SINGLEQ` notes that enabling single queue support increases driver size and adds runtime checks on hot paths. A typo in the help text says `runtme`, but it has no build impact. Missing dependency selections would appear later as unresolved symbols or disabled functionality.

## Test/Build Signals

Build matrix coverage should include `IDPF=m` or `y`, `IDPF_SINGLEQ=y`, and PTP enabled/disabled states. A successful module build should produce an `idpf` module when `IDPF=m`.
