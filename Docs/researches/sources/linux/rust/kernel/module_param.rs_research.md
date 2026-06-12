# Research: sources/linux/rust/kernel/module_param.rs

## Purpose
This file supports Rust module parameters. It defines parsing traits, storage access, kernel parameter operation statics, and the C `set` callback used by module initialization or module loading.

## Important APIs/data structures
`KernelParam` wraps `bindings::kernel_param` and marks it `Sync` because C serializes access. `ModuleParam` is implemented for supported `Copy` integer types and parses from `BStr`. `ModuleParamAccess<T>` stores a `SetOnce<T>` plus a default value and exposes `value()`. `make_param_ops!` generates `kernel_param_ops` statics such as `PARAM_OPS_U32`.

## Control flow
When the module subsystem sets a parameter, `set_param<T>` validates the incoming C string pointer, converts it to `CStr` then `BStr`, parses `T`, obtains the `SetOnce<T>` from the kernel parameter's `arg`, and populates it. A second population attempt returns `EEXIST`; a null value returns `EINVAL`.

## Dependencies
The file depends on `bindings::kernel_param`, `bindings::kernel_param_ops`, `sync::SetOnce`, `str::BStr`, `str::parse_int::ParseInt`, errno constants, and generated module macro code that passes the correct `arg` pointer.

## Integration points
The Rust `module!` macro instantiates `ModuleParamAccess<T>` and references the generated parameter ops. Driver code reads parameter values through `ModuleParamAccess::value`, which returns either the parsed value or the default.

## Risks
The current support is intentionally read-only and not readable from sysfs. The `ModuleParam` trait is `Copy` to avoid destructor issues during teardown. Safety depends on generated module code passing a kernel parameter whose `arg` points to the correct `SetOnce<T>` storage.

## Test/build signals
There are no local tests. Build signals are integer parsing implementations, generated `PARAM_OPS_*` statics, and successful module macro expansion against `ModuleParamAccess::as_void_ptr`.
