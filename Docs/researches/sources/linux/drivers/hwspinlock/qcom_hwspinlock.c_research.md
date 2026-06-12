# Research: sources/linux/drivers/hwspinlock/qcom_hwspinlock.c

## Purpose

This file implements the Qualcomm hardware mutex provider for the generic hwspinlock framework. It supports both syscon-backed and direct-MMIO backed mutex register layouts.

## Important APIs/data structures

`struct qcom_hwspinlock_of_data` describes compatible-specific register offset, stride, and optional regmap configuration. The provider uses `regmap_field` objects as each lock's `priv`. `qcom_hwspinlock_ops` provides `trylock`, `unlock`, and `bust`.

Constants include `QCOM_MUTEX_APPS_PROC_ID` as the local processor owner ID and `QCOM_MUTEX_NUM_LOCKS` as the fixed count of 32 locks.

## Control flow

Probe first tries `qcom_hwspinlock_probe_syscon()`, which parses a `syscon` phandle plus offset and stride cells. If there is no syscon phandle, it falls back to `qcom_hwspinlock_probe_mmio()`, which maps the platform resource and initializes a regmap from compatible-specific configuration. It then allocates a 32-lock bank, creates one full-register regmap field per lock, stores it in `lock[i].priv`, and registers the bank at base ID 0.

Trylock writes the APPS processor ID into the mutex field, reads it back, and succeeds only if ownership matches. Unlock reads the owner for diagnostics, warns if the local processor does not own it, and writes zero. Bust reads the owner and clears the lock only when it matches the caller-provided remote ID.

## Dependencies

The driver depends on platform/OF matching, regmap, regmap fields, optional syscon MFD support, MMIO mapping, and the hwspinlock core. Its Kconfig selects `MFD_SYSCON`.

## Integration points

It matches several Qualcomm compatibles including `qcom,sfpb-mutex`, `qcom,tcsr-mutex`, and SoC-specific TCSR mutex variants. Device-tree bindings can either expose a syscon phandle with offset/stride data or direct MMIO resources. Consumers use generic hwspinlock APIs after registration.

## Risks

Base ID and lock count are fixed, so systems with multiple banks or different counts would need changes. Trylock returns regmap errors directly; the core treats nonzero provider return as success, so negative errors from `trylock()` are potentially ambiguous in the core contract. Unlock logs but still writes zero if ownership differs, which can release a lock held by another processor if the hardware reports unexpected ownership. Syscon property parsing requires offset and stride indexes.

## Test/build signals

Build tests should cover syscon and MMIO-compatible paths. Runtime validation should verify lock field addresses from offset/stride, owner ID write/read semantics, bust behavior for matching and nonmatching owners, and DT probe failure when syscon data is incomplete.
