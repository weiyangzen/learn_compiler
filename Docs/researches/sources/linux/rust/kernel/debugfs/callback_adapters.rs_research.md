# Research: sources/linux/rust/kernel/debugfs/callback_adapters.rs

## Purpose
`callback_adapters.rs` lets debugfs users supply read/write callbacks as values instead of implementing debugfs traits directly on their backing data type.

## Important APIs/data structures
- Unsafe trait `Adapter` states that an adapter type can be represented as its `Inner` type.
- `FormatAdapter<D, F>` implements `Writer` by calling a formatter callback `F`.
- `WritableAdapter<D, W>` implements `Reader` by calling a write/update callback `W`, while delegating `Writer` to its inner type when available.
- `NoWriter<D>` strips writer support for write-only callback files.
- `materialize_zst<F>()` creates a static reference to an inhabited zero-sized callback type.

## Control flow
Debugfs callback constructors choose an adapter type and then ask `FileOps::adapt` to reinterpret the adapter vtable as a vtable for the original backing data. When a read or write callback fires, the adapter obtains a reference to the zero-sized callback type with `materialize_zst` and calls it with the backing object.

## Dependencies
- Uses debugfs `Reader` and `Writer` traits.
- Uses `fmt::Formatter` and `UserSliceReader` for text output and write parsing.
- Relies on `Deref` for adapters that expose the wrapped backing data.

## Integration points
- `debugfs.rs` uses `FormatAdapter` for `read_callback_file`.
- `debugfs.rs` uses `WritableAdapter<FormatAdapter<_, _>, _>` for read/write callback files.
- `debugfs.rs` uses `WritableAdapter<NoWriter<_>, _>` for write-only callback files.
- `file_ops.rs` consumes the `Adapter` contract to transmute `FileOps<Adapter>` into `FileOps<Inner>`.

## Risks
- The callbacks must be zero-sized and inhabited; the API enforces this through non-capturing closure/function-item usage, and `materialize_zst` asserts the size.
- `Adapter` is unsafe because a wrong representation claim would make `FileOps::adapt` unsound.
- Adding stateful callbacks would break the current materialization model.

## Test/build signals
- Callback debugfs constructors compile only when callback signatures satisfy the exact trait bounds.
- Build coverage should include read-only, write-only, and read/write callback file instantiations.
- Miri-style reasoning around ZST materialization is important, but kernel build/type checks are the main signal here.
