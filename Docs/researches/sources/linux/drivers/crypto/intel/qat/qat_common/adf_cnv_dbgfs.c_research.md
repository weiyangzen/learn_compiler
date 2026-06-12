# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cnv_dbgfs.c

## Purpose
This file implements a debugfs seq-file that exposes per-AE CNV/compression error statistics. It queries firmware for each non-admin AE, decodes the packed latest-error fields into readable error categories, and prints a stable snapshot for each file open.

## Important APIs/Data Structures
Important structures are `cnv_err_stats` and `ae_cnv_errors`. Key APIs are `cnv_err_stats_alloc()`, the seq-file callbacks, and `adf_cnv_dbgfs_add()`/`adf_cnv_dbgfs_rm()`.

## Control Flow
Open allocates a fresh snapshot by walking all non-admin AEs and calling `adf_get_cnv_stats()`. The seq-file then iterates that snapshot rather than live firmware state, and release frees it. If compression is not configured, the add path installs a stub file that just reports that fact.

## Dependencies
It depends on debugfs/seq_file helpers, the admin CNV-stats helper, and device-capability checks.

## Integration Points
It is one specialized observability endpoint plugged into the broader debugfs orchestration handled by `adf_dbgfs.c`.

## Risks
The main risks are stale-open snapshots and partial suppression of unsupported AEs, which keeps the interface robust but can hide per-engine feature asymmetry.

## Test/Build Signals
Signals are readable debugfs output, explicit “device not started” failures, and graceful fallback when compression is absent. There are no self-tests.
