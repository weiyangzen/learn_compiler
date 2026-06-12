# Research: sources/linux/rust/kernel/debugfs/traits.rs

## Purpose
`traits.rs` defines the typed contracts for values exported through Rust DebugFS files, covering formatted text output, text parsing, binary output, and binary input.

## Important APIs/data structures
- `Writer` formats a value into a `fmt::Formatter`; it is blanket-implemented for `fmt::Debug` and delegated through `Mutex<T>`.
- `Reader` updates a value from a `UserSliceReader`; implementations support `Mutex<T: FromStr>` and atomic integers.
- `BinaryWriter` writes byte representations with an offset; implementations cover `AsBytes`, `Mutex`, `Box`, `Pin<Box>`, `Arc`, and `Vec`.
- `BinaryReaderMut` reads binary input through `&mut self`.
- `BinaryReader` reads binary input through interior mutability; implementations delegate through `Mutex`, `Box`, `Pin<Box>`, and `Arc`.

## Control flow
Text output calls `Writer::write`; default output is debug formatting plus newline. Text input copies bounded userspace data into a small stack buffer, parses UTF-8, trims whitespace, and updates a mutex-protected or atomic value.

Binary output/input uses `UserSliceWriter::write_slice_file` and `UserSliceReader::read_slice_file` over byte views supplied by `AsBytes` and `FromBytes`. Container implementations delegate to inner values while preserving locking or ownership semantics.

## Dependencies
- `fmt`, `UserSliceReader`, `UserSliceWriter`, and `fs::file::Offset`.
- `Mutex`, `Arc`, and atomic wrappers.
- `transmute::{AsBytes, FromBytes}` for safe byte reinterpretation.
- `alloc::Allocator` for boxed and vector-backed implementations.

## Integration points
- `file_ops.rs` consumes these traits to build debugfs vtables.
- `debugfs.rs` exposes file constructors whose trait bounds select the right file operation table.
- `dma.rs` implements `BinaryWriter` for `Coherent<T>`.

## Risks
- Blanket `Writer for T: Debug` is convenient but can produce unstable text across Rust versions.
- Text `Reader` stack buffers limit accepted input size: 128 bytes for `Mutex<T>` and 21 bytes for atomics.
- Binary implementations depend on correct `AsBytes`/`FromBytes` implementations for layout and validity.
- Atomic writes use relaxed ordering, so debugfs users must not infer synchronization guarantees from writes.

## Test/build signals
- Doctests and compile tests should instantiate common `Mutex`, atomic, boxed, vector, and `Arc` file backings.
- Runtime tests should cover invalid UTF-8, parse failures, oversized writes, and binary offset behavior.
- Build failures around `AsBytes`/`FromBytes` bounds are expected for non-byte-safe types.
