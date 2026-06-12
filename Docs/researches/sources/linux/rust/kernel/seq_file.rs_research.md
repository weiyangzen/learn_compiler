# Research: sources/linux/rust/kernel/seq_file.rs

## Purpose

This file exposes a minimal Rust formatting bridge for Linux `seq_file` output. It lets kernel Rust code use ordinary Rust format arguments while writing to C seq-file callbacks.

## Important APIs and Data Structures

`SeqFile` is a transparent wrapper around `bindings::seq_file` plus `NotThreadSafe`, encoding that access is single-threaded. `SeqFile::from_raw` constructs a borrowed wrapper from a raw C pointer. `call_printf` is the formatting sink, and the exported `seq_print!` macro provides ergonomic syntax.

## Control Flow

A C callback hands a raw `struct seq_file *` to Rust, which unsafe `from_raw` converts to `&SeqFile` after the caller proves validity and exclusivity. `seq_print!` packages Rust format tokens with `fmt!` and calls `call_printf`. `call_printf` invokes `seq_printf` with `%pA`, passing a pointer to `fmt::Arguments`.

## Dependencies

The module depends on `bindings::seq_printf`, kernel `fmt`, `CStrExt::as_char_ptr` for the C format string, `Opaque`, and `NotThreadSafe`.

## Integration Points

Rust procfs, debugfs, and other seq-file providers can use `seq_print!(m, "...", args...)` from their show functions after receiving a validated seq-file pointer from C glue.

## Risks

`from_raw` is unsafe because incorrect lifetime, invalid pointer, or concurrent access violates the wrapper invariants. `call_printf` does not surface formatting or seq-file write errors, matching the simple C printf-style flow.

## Test and Build Signals

There are no local tests. Build validation depends on `%pA` support in the kernel formatting bridge and on generated seq-file bindings.
