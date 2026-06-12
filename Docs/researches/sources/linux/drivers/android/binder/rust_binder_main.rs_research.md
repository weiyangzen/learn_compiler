# Research: sources/linux/drivers/android/binder/rust_binder_main.rs

## Purpose
This is the Rust Binder module root. It defines module initialization, global layout exports for C helpers, the common read-side work-delivery abstractions, Rust-backed file operations exposed to binderfs, and binderfs debug/show entry points that enumerate contexts and processes.

## Important APIs/Data Structures
- `module!` declaration for `rust_binder`.
- `RUST_BINDER_LAYOUT`: exported offset table bridging Rust internals to C.
- `BinderReturnWriter`: centralizes BR code/payload writes and stats accounting.
- `DeliverToRead` trait and `DTRWrap<T>` wrapper: generic infrastructure for process/thread todo lists.
- `DeliverCode`: simple queued work item for standalone BR codes like `BR_TRANSACTION_COMPLETE`.
- Global `BINDER_SHRINKER`.
- Exported C entry points: `rust_binder_new_context`, `rust_binder_remove_context`, `rust_binder_open`, `rust_binder_release`, `rust_binder_ioctl`, `rust_binder_mmap`, `rust_binder_poll`, `rust_binder_flush`, and the four `rust_binder_*_show` functions.
- `BinderfsProcFile`: RAII wrapper around binderfs per-process log dentries.

## Control Flow
Module init initializes global context storage, registers the shrinker, and initializes binderfs. Binder file operations then enter through C-callable exported functions. `rust_binder_open` resolves the binderfs device context, opens a new `Process`, optionally creates a binderfs per-proc log file, and stores the foreign-owned `Arc<Process>` in `file->private_data`. Subsequent `ioctl`, `mmap`, `poll`, `flush`, and `release` calls borrow or reclaim that process pointer and forward to `process.rs`.

On the read side, multiple modules queue work items implementing `DeliverToRead`. `BinderReturnWriter` records trace/stat counters before writing BR codes to user memory. `DTRWrap` provides the list-link wrapper required to store heterogeneous work items in linked lists. `DeliverCode` covers trivial code-only replies without a richer object.

The four `*_show_impl` helpers enumerate all contexts and processes, then delegate to per-process debug/stat printers. `BinderfsProcFile` ensures binderfs per-pid log entries are removed when the owning process drops its handle.

## Dependencies
- Pulls together `context`, `process`, `thread`, `page_range`, `stats`, `node`, `transaction`, and `trace`.
- Links to binderfs C support through the generated `binderfs` extern block and exported `rust_binder_fops`.
- Exposes layout constants derived from `process.rs`, `node.rs`, and `transaction.rs`.

## Integration Points
- Primary bridge between binderfs C code and Rust Binder process logic.
- Central place where stats and tracing are updated on BR writes.
- Supplies debug surfaces consumed by binderfs `binder_logs`.

## Risks
- `RUST_BINDER_LAYOUT` must remain synchronized with the real Rust object layouts used by C trace accessors.
- The foreign-ownership pattern around `file->private_data` is sound only if every open/release path pairs correctly.
- `BinderReturnWriter` is the universal BR emission point; mistakes here would skew both protocol output and stats/tracing.

## Test/Build Signals
- Build signals include module registration, successful linkage of all exported C symbols, and trace/stat integration.
- Runtime validation includes successful binderfs mount/open/ioctl flow, visible binder log files, and coherent stats/state/transactions seq_file output.
