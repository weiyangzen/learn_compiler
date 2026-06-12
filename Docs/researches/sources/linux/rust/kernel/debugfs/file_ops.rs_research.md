# Research: sources/linux/rust/kernel/debugfs/file_ops.rs

## Purpose
`file_ops.rs` builds typed `bindings::file_operations` tables for Rust debugfs text and binary files.

## Important APIs/data structures
- `FileOps<T>` stores a C `file_operations` table, file mode, and the backing data type marker.
- Traits `ReadFile`, `ReadWriteFile`, `WriteFile`, `BinaryReadFile`, `BinaryWriteFile`, and `BinaryReadWriteFile` provide static vtables for each capability combination.
- `writer_open` and `writer_act` bridge `Writer` to `single_open`/`seq_file`.
- `write` and `write_only_write` bridge `Reader` to user-slice parsing.
- `blob_read` and `blob_write` bridge binary traits to offset-aware file IO.

## Control flow
Text read files open through `single_open`, store the backing pointer in `seq_file.private`, and print via `Writer::write`. Text writes read the userspace buffer into a `UserSliceReader` and call `Reader::read_from_slice`.

Binary files use `simple_open` to put inode private data into file private data. Reads call `BinaryWriter::write_to_slice`; writes call `BinaryReader::read_from_slice`; both update the `file::Offset` provided by VFS.

## Dependencies
- Debugfs trait contracts from `traits.rs`.
- Adapter representation contract from `callback_adapters.rs`.
- Kernel file helpers: `seq_file`, `seq_read`, `single_open`, `simple_open`, `default_llseek`, and `UserSlice`.
- `CONFIG_DEBUG_FS` controls whether `FileOps` stores/dereferences actual C operations and modes.

## Integration points
- `debugfs.rs` selects these vtables for all `Dir` and `ScopedDir` file constructors.
- `entry.rs` passes the vtable and mode to `debugfs_create_file_full`.
- Callback adapters use `FileOps::adapt` to reuse vtables for representation-compatible adapter types.

## Risks
- `FileOps<T>` relies on every C callback receiving a private pointer to a live `T`.
- Incorrect offset handling in binary readers/writers can expose partial or repeated data.
- Text write files return the original byte count after successful parsing; parsers must consume/validate the full userspace slice.
- Any incorrect `Adapter` implementation makes `FileOps::adapt` unsound.

## Test/build signals
- Compile-time instantiation of all six vtable traits checks signatures and modes.
- Runtime debugfs tests should verify `0400`, `0200`, and `0600` behavior, seq reads, binary offsets, and write error propagation.
- Builds with `CONFIG_DEBUG_FS=n` should not require actual C file operation fields.
