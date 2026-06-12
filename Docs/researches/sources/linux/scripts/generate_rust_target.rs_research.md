# Research: sources/linux/scripts/generate_rust_target.rs

## Purpose
This Rust host program converts `include/config/auto.conf` from stdin into a custom rustc target specification JSON-like document for kernel Rust builds on architectures that do not use a built-in rustc target.

## Important APIs/Data Structures
`Value` is a minimal JSON value enum covering booleans, numbers, strings, arrays, and objects. `TargetSpec` wraps an ordered vector of key-value pairs and exposes `push()`. `KernelConfig` wraps a `HashMap<String, String>` with `from_stdin()`, `has(option)`, and `rustc_version_atleast()`.

## Control Flow
`main()` reads config lines, detects the architecture, and either panics for architectures using built-in targets or emits the x86/x86_64 target fields. It builds data layout, LLVM target, pointer width, soft-float ABI, sanitizer support, and selected mitigation features based on config symbols and rustc version. It appends common target options such as disabled GDB scripts, frame pointer policy, disabled stack probes, and big-endian override.

## Dependencies
The program depends only on the Rust standard library. Its inputs are `CONFIG_*` keys from `auto.conf`, especially architecture symbols, mitigation symbols, endian selection, UML state, and `CONFIG_RUSTC_VERSION`.

## Integration Points
Kbuild invokes it when generating the rustc target file for kernel Rust compilation. Its output feeds rustc as the custom target specification.

## Risks
The JSON writer intentionally does no escaping, so all strings must remain controlled literals. Architecture handling is intentionally narrow; unsupported combinations panic. Rust version thresholds change emitted value types and ABI keys, so version drift can break older or newer rustc behavior.

## Test/Build Signals
Build signals are successful generation from `auto.conf`, rustc accepting the target spec, and expected panics for built-in or unsupported architectures. x86 builds should show correct retpoline/SLS feature strings when those configs are enabled.
