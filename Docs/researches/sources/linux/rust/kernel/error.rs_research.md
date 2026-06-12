# Research: sources/linux/rust/kernel/error.rs

## Purpose
This file defines the Rust kernel error model: a compact `Error` wrapper around negative kernel `errno` values, a kernel-style `Result` alias, and helpers for converting between C integer/pointer error conventions and Rust results. It is the common bridge used by Rust abstractions that call C kernel APIs.

## Important APIs and Data Structures
- `pub mod code` declares constants such as `EINVAL`, `ENOMEM`, `EPROBE_DEFER`, and restart/internal kernel errors using binding errno values.
- `pub struct Error(NonZeroI32)` stores a valid negative errno. Its invariant is `>= -MAX_ERRNO && < 0`.
- `Error::from_errno`, `to_errno`, `to_ptr`, and `name` convert between kernel errno representations and debug output.
- `pub type Result<T = (), E = Error>` standardizes fallible kernel APIs.
- `to_result(err)` maps negative C return codes to `Err(Error)` and nonnegative values to `Ok(())`.
- `from_err_ptr(ptr)` decodes kernel error pointers while preserving null as a successful null pointer.
- `from_result(f)` adapts a Rust `Result<T>` closure back into a C-style integer result.
- `VTABLE_DEFAULT_ERROR` supplies the default panic/error message used by vtable-generated defaults.

## Control Flow
`Error::from_errno` first tries the const checked constructor; invalid inputs warn and collapse to `EINVAL`. C calls returning integers typically feed into `to_result`, which exits early on negative values. C calls returning `ERR_PTR` values feed into `from_err_ptr`, which calls `IS_ERR`/`PTR_ERR` and constructs an unchecked `Error` only after C says the pointer is in error range. Rust callbacks exposed to C wrap their body in `from_result`, returning the success value or a negative errno cast through `i16`.

## Dependencies
The file depends on generated `bindings` for errno constants, `MAX_ERRNO`, `ERR_PTR`, `IS_ERR`, `PTR_ERR`, and optional block status conversion. It uses `crate::fmt`, `crate::str::CStr`, allocation/layout error types, integer conversion errors, and UTF-8 errors for `From` conversions. Debug names depend on `bindings::errname` except under `testlib`.

## Integration Points
Nearly every Rust kernel subsystem imports `Result`, `Error`, `code::*`, `to_result`, `from_result`, or `from_err_ptr`. Device, driver, firmware, I/O, IOMMU, I2C, and filesystem wrappers use these helpers to convert C return conventions into Rust control flow. `Error::to_ptr` lets Rust wrappers return kernel-style pointer errors where C APIs require them.

## Risks
The main correctness risk is violating the errno invariant through unchecked construction; the file limits that to places where kernel helpers prove the range. `from_result` assumes errno values fit in `i16`, matching `MAX_ERRNO`; changes to kernel errno range would need review. `name` relies on static NUL-terminated strings from C. Invalid `from_errno` inputs are treated as bugs but only warn and return `EINVAL`, which can hide the original bad value after logging.

## Test/Build Signals
Doctests cover `Error::from_errno`, result propagation, and `from_err_ptr` behavior. Build-time signals include successful binding of errno constants in `declare_err!`, cfg-sensitive `testlib` and `CONFIG_BLOCK` paths, and ordinary users compiling through the ubiquitous `Result` alias.
