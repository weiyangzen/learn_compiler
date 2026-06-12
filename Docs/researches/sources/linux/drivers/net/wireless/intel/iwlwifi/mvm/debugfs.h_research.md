# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/debugfs.h

## Purpose
This header provides common macro templates for MVM debugfs file operations. It reduces boilerplate for read-only, write-only, and read/write debugfs files whose real write handlers accept a typed private-data pointer plus a bounded kernel buffer.

## Important APIs/Data Structures
- `MVM_DEBUGFS_READ_FILE_OPS(name)` creates `iwl_dbgfs_<name>_ops` with `.read`, `.open = simple_open`, and generic llseek.
- `MVM_DEBUGFS_WRITE_WRAPPER(name, buflen, argtype)` copies userspace data into a fixed-size zeroed buffer and calls `iwl_dbgfs_<name>_write(arg, buf, buf_size, ppos)`.
- `_MVM_DEBUGFS_READ_WRITE_FILE_OPS(name, buflen, argtype)` combines the write wrapper with a `.read` operation.
- `_MVM_DEBUGFS_WRITE_FILE_OPS(name, buflen, argtype)` creates write-only operations.
- The `argtype` parameter lets `debugfs.c` use `struct iwl_mvm` while `debugfs-vif.c` uses `struct ieee80211_vif` or link-conf variants.

## Control Flow
At compile time, a source file defines a concrete macro alias with its desired private-data type, invokes the macro for each debugfs entry, and then passes the generated `iwl_dbgfs_<name>_ops` to `debugfs_create_file()`. At runtime, write wrappers copy at most `buflen - 1` bytes from userspace, leave the buffer NUL-terminated, and dispatch to the typed real handler.

## Dependencies
- Depends on Linux `struct file_operations`, `copy_from_user()`, `simple_open`, and `generic_file_llseek`.
- Requires each macro invocation to have matching `iwl_dbgfs_<name>_read()` and/or `iwl_dbgfs_<name>_write()` functions in the including C file.
- Relies on `file->private_data` being the `argtype *` supplied when the debugfs file was created.

## Integration Points
- Used by `mvm/debugfs.c` for device-wide files.
- Used by `mvm/debugfs-vif.c` for VIF and link files.
- Establishes the common write-handler signature used across the MVM debugfs implementation.

## Risks
- The wrapper silently truncates writes larger than `buflen - 1`; handlers must treat `count`/`buf_size` as the copied size, not the original userspace write length.
- Type safety is macro-based only; wrong `argtype` or wrong private data at file creation will miscast `file->private_data`.
- The generated operations use generic llseek even for command-like files, so handlers should not rely on position semantics unless explicitly designed.
- Macro expansion can obscure missing prototypes or handler name mismatches until compile time.

## Test/Build Signals
- Compile errors are the main signal for missing handler functions or incompatible signatures.
- Runtime validation is done through debugfs reads/writes confirming that private data is interpreted correctly and oversized input is safely truncated.
- Both global and per-VIF debugfs builds should be tested because they instantiate the same macros with different private data types.
