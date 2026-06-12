# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_fw_counters.c

## Purpose
This file implements a debugfs view that snapshots per-acceleration-engine firmware request/response counters for a started QAT device. It allocates a temporary table, populates it by querying non-admin AEs, and exposes the result through a `seq_file`.

## Important APIs/Data Structures
- `struct adf_ae_counters`: stores one AE index plus `Requests` and `Responses` values.
- `struct adf_fw_counters`: flexible-array container sized by `ae_count`.
- `adf_fw_counters_get()`: validates device state, counts eligible AEs, allocates storage, and loads counters.
- `adf_fw_counters_load_from_device()`: iterates `hw_data->ae_mask & ~hw_data->admin_ae_mask` and calls `adf_get_ae_fw_counters()`.
- `qat_fw_counters_sops` and `qat_fw_counters_fops`: glue the snapshot into debugfs/`seq_file`.

## Control Flow
`qat_fw_counters_file_open()` is the entrypoint for readers. It builds a fresh snapshot with `adf_fw_counters_get()`, opens the seq file, and stashes the allocated table in `seq_file->private`. Iteration starts with a header row via `SEQ_START_TOKEN`, then returns one `struct adf_ae_counters` per non-admin AE. `qat_fw_counters_seq_show()` prints either column labels or one line of numeric counters. `qat_fw_counters_file_release()` frees the snapshot and delegates to `seq_release()`.

## Dependencies
The file depends on `adf_accel_devices.h` and `adf_common_drv.h` for device helpers/macros such as `GET_HW_DATA`, `GET_DEV`, and `adf_dev_started()`. It depends on `adf_admin.h` for `adf_get_ae_fw_counters()`, and on kernel debugfs/seq-file APIs for file exposure.

## Integration Points
`adf_fw_counters_get()` reads `hw_data->ae_mask`, `admin_ae_mask`, and `GET_MAX_ACCELENGINES(accel_dev)`, so it is tied to the device description prepared elsewhere. The file operations are the visible integration point for debugfs readers, and the exported add/remove helpers declared in the paired header are how the wider driver wires this feature in and out of the device debugfs tree.

## Risks
The snapshot is only available when `adf_dev_started()` is true, so debugfs reads during init/shutdown fail. Counter loading is all-or-nothing: any `adf_get_ae_fw_counters()` failure aborts the whole read. The code relies on the AE mask not exceeding the precomputed `ae_count`; if masks diverge unexpectedly it returns `-EINVAL`.

## Test/Build Signals
This file is kernel-only code built around `debugfs`, `seq_file`, and `THIS_MODULE`. The use of `static_assert`, flexible-array allocation via `kmalloc_flex()`, and `EXPORT_SYMBOL_GPL`-style driver integration patterns indicate it is expected to compile as part of the in-kernel QAT driver rather than as a standalone unit.
