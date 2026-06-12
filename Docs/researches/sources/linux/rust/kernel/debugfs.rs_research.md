# Research: sources/linux/rust/kernel/debugfs.rs

## Purpose
`debugfs.rs` is the public Rust DebugFS facade. It exposes owning directory/file handles and scoped directory construction so Rust kernel code can publish diagnostic state with lifetimes tied to Rust values.

## Important APIs/data structures
- `Dir` is a cloneable owning handle to a debugfs directory. It creates root directories, subdirectories, and owned files.
- `File<T>` owns a `Scope<T>` and dereferences to the backing data.
- `Scope<T>` pins data and stores the debugfs entry so entries are removed before backing data is dropped.
- `ScopedDir<'data, 'dir>` creates non-owning files and subdirectories inside a `Scope`.
- Re-exported traits `Writer`, `Reader`, `BinaryWriter`, `BinaryReader`, and `BinaryReaderMut` define text and binary file behavior.

## Control flow
Directory creation goes through `Dir::create`, which returns a real `Entry` when `CONFIG_DEBUG_FS` is enabled and a no-op handle otherwise. File creation uses `Dir::create_file`, building a `Scope<T>` where the data is initialized first, then `Entry::dynamic_file` receives a pointer to that data and matching `FileOps<T>`.

Scoped directory flow starts with `Dir::scope` or `Scope::dir`. The initializer receives borrowed data and a `ScopedDir`; files created there intentionally do not return owning handles because the final `Scope` owns the root entry and removes the whole tree on drop.

## Dependencies
- Internal modules: `traits`, `callback_adapters`, `file_ops`, and conditionally `entry`.
- Kernel abstractions: `Arc`, `PinInit`, `KBox`, `CStr`, `UserSliceReader`, and Rust formatting.
- `CONFIG_DEBUG_FS` controls whether the implementation calls real debugfs APIs or becomes no-op.

## Integration points
- Drivers and subsystems call `Dir::new`, `subdir`, `read_only_file`, `read_write_file`, binary variants, and callback variants.
- `Dir::scope` integrates a debugfs directory tree with an arbitrary driver data object.
- `dma::Coherent` implements `debugfs::BinaryWriter`, so coherent DMA buffers can be exposed through the binary file API.

## Risks
- Callback file helpers require function items or non-capturing closures because callback adapters materialize zero-sized callback values.
- The drop order in `Scope<T>` is safety-critical: entries must be removed before data is dropped.
- `Dir(None)` silently disables all children after parent allocation failure, so users should not rely on file creation success as a runtime signal.
- `ScopedDir` intentionally forgets child `Entry` handles; cleanup relies on debugfs recursive removal from the owning scope entry.

## Test/build signals
- Build with `CONFIG_DEBUG_FS=y` checks the FFI entry/file creation path and callback vtables.
- Build with `CONFIG_DEBUG_FS=n` checks the no-op path and dead-parameter allowances.
- Rust doctests/examples exercise owned files, callback files, scopes, and directory nesting at compile time.
