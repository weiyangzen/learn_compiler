# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cfg.c

## Purpose
This file implements the per-device linked-list configuration database. It allocates the config store, manages sections and key/value pairs under a rwsem, exposes the current config through debugfs, and supports idempotent updates used by family probe code and userspace control ioctls.

## Important APIs/Data Structures
Important structures are `adf_cfg_device_data`, `adf_cfg_section`, and `adf_cfg_key_val`. Key APIs are `adf_cfg_dev_add()`, `adf_cfg_dev_remove()`, `adf_cfg_section_add()`, `adf_cfg_add_key_value_param()`, `adf_cfg_get_param_value()`, and the debugfs helpers.

## Control Flow
The write path creates or finds a section, formats the incoming value as decimal, hex, or string, and under the config lock either inserts a new key, replaces a changed one, or discards a duplicate-value update. The debugfs read path walks the section list and prints an INI-like view of the store.

## Dependencies
It depends on kernel list, rwsem, seq_file, and debugfs support plus the common driver structures.

## Integration Points
It is the mutable configuration substrate consumed by service parsing, startup policy, and the userspace control path.

## Risks
The main risks are stringly typed semantics and linked-list mutation correctness. Invalid data can sit in the store until some later consumer tries to interpret it.

## Test/Build Signals
Signals are exported symbols, readable debugfs output, and explicit errors for missing sections or unknown value types. There are no self-tests.
