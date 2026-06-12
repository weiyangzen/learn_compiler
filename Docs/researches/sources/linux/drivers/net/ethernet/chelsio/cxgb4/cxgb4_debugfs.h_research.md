# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_debugfs.h

## Purpose
`cxgb4_debugfs.h` declares the small shared interface for cxgb4 debugfs support. It defines the debugfs file descriptor table type, the reusable seq-table container, a hex conversion helper, and exported setup/helpers used by the debugfs implementation and other cxgb4 code.

## Important APIs/Data Structures
- `struct t4_debugfs_entry` holds a debugfs file name, `file_operations`, mode, and an 8-bit data discriminator used as an offset from the adapter pointer.
- `struct seq_tab` is a variable-length table buffer for `seq_file` output, with row count, row width, header flag, and a per-row show callback.
- `hex2val()` converts a hexadecimal character to a numeric nibble for parsers such as RSS key writes.
- `seq_open_tab()` allocates and initializes a private `seq_tab`.
- `t4_setup_debugfs()` creates the adapter debugfs tree contents.
- `add_debugfs_files()` registers arrays of `t4_debugfs_entry`.
- `mem_open()` prepares adapter memory/flash debugfs reads.

## Control Flow
Callers normally invoke `t4_setup_debugfs()` once an adapter has a `debugfs_root`. That function uses `add_debugfs_files()` and per-file operations from `cxgb4_debugfs.c`. Individual table-style debug files call `seq_open_tab()` at open time, fill `seq_tab.data`, and rely on the common seq operations to iterate rows.

## Dependencies
The header includes `linux/export.h` and relies on forward-visible kernel types such as `struct file`, `struct inode`, `struct seq_file`, `struct file_operations`, and `struct adapter` from including contexts. It is coupled to the implementation in `cxgb4_debugfs.c` and to adapter-private pointer arithmetic used by `t4_debugfs_entry.data`.

## Integration Points
`cxgb4_debugfs.c` is the primary consumer. Other driver files can call `t4_setup_debugfs()` during adapter setup and can reuse `add_debugfs_files()` for additional feature-specific nodes. The shared `seq_tab` helper gives all table dumpers a consistent allocation and iteration pattern.

## Risks
The `data` field in `struct t4_debugfs_entry` is only one byte and is interpreted as a byte offset added to an adapter pointer; it is suitable for small discriminators like mailbox or trace indices but not arbitrary object offsets. `hex2val()` assumes the caller has already checked `isxdigit()`. `seq_tab` uses a flexible array, so callers must pass correct row widths and fill exactly the expected buffer layout.

## Test/Build Signals
Build signals are successful compilation of debugfs-enabled cxgb4 code and type compatibility with the file operations declared in `cxgb4_debugfs.c`. Runtime signals include correct debugfs file creation, table files opening without allocation errors, and parsers using `hex2val()` rejecting non-hex input before conversion.
