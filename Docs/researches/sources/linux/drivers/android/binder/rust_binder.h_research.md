# Research: sources/linux/drivers/android/binder/rust_binder.h

## Purpose
This header is the C-facing ABI shim for the Rust Binder driver. It exposes binderfs helper declarations, opaque Rust object typedefs, and layout-based inline accessors so C tracepoint code can inspect Rust-owned Binder objects without understanding Rust internals.

## Important APIs/Data Structures
- Binderfs exports declared for Rust/C linkage: `init_rust_binderfs`, `rust_binderfs_create_proc_file`, `rust_binderfs_remove_file`.
- Opaque handles: `rust_binder_transaction`, `rust_binder_process`, `rust_binder_node`.
- Layout structs: `rb_process_layout`, `rb_transaction_layout`, `rb_node_layout`, and aggregate `rust_binder_layout`.
- `extern const struct rust_binder_layout RUST_BINDER_LAYOUT`: offset table populated by Rust.
- Inline accessors such as `rust_binder_transaction_debug_id`, `rust_binder_transaction_target_node`, `rust_binder_process_task`, and `rust_binder_node_ptr`.

## Control Flow
There is no runtime control flow beyond inline pointer arithmetic. C code reads offsets from `RUST_BINDER_LAYOUT`, applies them to opaque pointers, and derives specific fields used by trace events. For nullable node pointers, `rust_binder_transaction_target_node` conditionally adds the node Arc data offset only when the field is non-null.

## Dependencies
- Includes Binder UAPI headers and depends on Rust supplying a matching `RUST_BINDER_LAYOUT`.
- Consumed by `rust_binder_events.c` / `.h` and `rust_binderfs.c`.
- Relies on internal Rust layout constants from `node.rs`, `process.rs`, and `transaction.rs`.

## Integration Points
- Bridges the Rust module and C tracepoint/binderfs support code.
- Makes trace events resilient to Rust implementation details as long as the exported offsets remain correct.

## Risks
- This is an ABI contract. Any Rust field reordering or wrapper change that is not reflected in `RUST_BINDER_LAYOUT` will silently corrupt trace output or cause invalid pointer dereferences.
- The inline accessors intentionally use raw pointer arithmetic on `void *`; safety depends entirely on the Rust-exported offsets being correct.

## Test/Build Signals
- Build signals are successful inclusion by C objects and linkage against the exported `RUST_BINDER_LAYOUT`.
- Runtime validation comes indirectly from sane Binder tracepoint output: correct transaction IDs, pids, node IDs, and codes indicate the layout bridge is still aligned.
