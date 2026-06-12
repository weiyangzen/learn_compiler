# Research: sources/linux/rust/kernel/str.rs

## Purpose

This file defines Rust kernel string utilities for byte strings, C strings, formatting into raw buffers, boolean parsing, and owned NUL-terminated strings.

## Important APIs and Data Structures

`BStr` is a transparent byte-string slice without UTF-8 guarantees. `CStrExt` extends `CStr` with kernel `c_char` pointer conversion, mutable unchecked construction, owned conversion, and ASCII case transformations. `b_str!` and `c_str!` create static byte/C strings. `RawFormatter`, `Formatter`, and `NullTerminatedFormatter` write formatted data into raw or borrowed buffers. `CString` owns a `KVec<u8>` guaranteed to contain exactly one trailing NUL.

## Control Flow

`BStr` display/debug formatting escapes non-printable bytes. `CStrExt` casts between CStr and bytes under documented NUL invariants. `RawFormatter` counts all bytes attempted while only copying the portion that fits; `Formatter` turns overflow into `fmt::Error`. `CString::try_from_fmt` first measures output, allocates exactly enough space, writes the formatted string plus NUL, checks for interior NUL with `memchr`, and then establishes the invariant.

## Dependencies

The module depends on allocator flags and `KVec`, `bindings::kstrtobool` and `memchr`, kernel `fmt`, `CStr` from the prelude, and the sibling `parse_int` module.

## Integration Points

Most Rust kernel modules can use these helpers for FFI names, sysfs/procfs parsing, kernel-format allocation, C API calls requiring `const char *`, and byte-safe display/debug output.

## Risks

Several helpers rely on layout-compatible casts between `CStr` and byte slices. Unsafe mutable construction must preserve trailing-NUL and no-interior-NUL invariants before the C string is reused. `RawFormatter` may report bytes beyond the actual buffer, so callers must use it only for sizing or with `Formatter` when overflow is an error.

## Test and Build Signals

The `rust_kernel_str` KUnit module tests UTF-8 conversion, CStr/BStr display and debug escaping, and all-byte formatting behavior. Doctests cover string macros, formatting, boolean parsing, and `CString` construction.
