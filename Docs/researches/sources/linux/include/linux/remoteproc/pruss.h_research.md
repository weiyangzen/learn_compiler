# Research: sources/linux/include/linux/remoteproc/pruss.h

## Purpose
This header exposes PRU-ICSS remoteproc user interfaces for TI PRU cores. It provides PRU identifiers, configurable constant table indices, PRU remoteproc get/put helpers, ctable configuration, and a helper to identify PRU remoteproc devices.

## Important APIs/data structures
`PRU_RPROC_DRVNAME` names the driver. `enum pruss_pru_id` identifies PRU0 and PRU1. `enum pru_ctable_idx` names constant table slots `PRU_C24` through `PRU_C31`. APIs are `pru_rproc_get`, `pru_rproc_put`, `pru_rproc_set_ctable`, and inline `is_pru_rproc`.

## Control flow
When `CONFIG_PRU_REMOTEPROC` is enabled, consumers request a PRU remote processor by device node and index, optionally configure a constant table entry, use the returned `rproc`, and release it. Without that config, inline fallbacks return `-EOPNOTSUPP` or no-op.

## Dependencies
It includes device and type headers and forward-declares `device_node` and `rproc`. The fallback path relies on `ERR_PTR` and `-EOPNOTSUPP` being available through normal Linux include context.

## Integration points
It integrates TI PRU client drivers with the generic remoteproc framework while preserving PRU-specific constant-table setup. `is_pru_rproc` ties device-driver string matching to `PRU_RPROC_DRVNAME`.

## Risks
Calling PRU helpers when the config is disabled must handle `ERR_PTR`. Constant table addresses are hardware-specific and wrong values can break PRU firmware memory access. Driver-name string matching is simple and depends on stable driver naming.

## Test/build signals
Build both enabled and disabled `CONFIG_PRU_REMOTEPROC` paths. Runtime signals include successful PRU acquisition/release, ctable programming, firmware boot, and client handling of `-EOPNOTSUPP` fallbacks.
