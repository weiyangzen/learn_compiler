# Research: sources/linux/rust/bindings/bindings_helper.h

## Purpose
This header is the input surface for bindgen-generated kernel Rust bindings. It pulls in selected kernel headers, applies workarounds for bindgen limitations, and defines constant helper symbols for C macros or expressions that bindgen cannot represent cleanly.

## Important APIs/Data Structures
The file exposes kernel types from ACPI, DRM, KUnit, auxiliary bus, bitmap, block, clock, completion, configfs, CPU, cpufreq, cpumask, credentials, device core, DMA, file system, firmware, interrupt, I/O, jump labels, MM, OF/platform, PCI, polling, PWM, refcount, regulator, scheduler, security, USB, wait queues, workqueues, xarray, and selected trace/events headers. It defines `RUST_CONST_HELPER_*` constants for alignment, page size, GFP flags, block features, file operation flags, xarray flags, VM flags, and GPU buddy flags.

## Control Flow
The header has no runtime control flow. Bindgen includes it, parses the included C declarations with `__BINDGEN__`, and emits Rust type/function/constant definitions. Conditional includes gate DRM panic QR and Android Binder Rust support. The early hrtimer include works around enum forward-reference behavior so generated enum representations stay stable.

## Dependencies
The header depends on a broad set of in-tree Linux C headers and on configuration symbols such as `CONFIG_DRM_PANIC_SCREEN_QR_CODE`, `CONFIG_GPU_BUDDY`, and `CONFIG_ANDROID_BINDER_IPC_RUST`. It also reaches into `drivers/base/base.h` for driver-core private structures needed by Rust driver-core code.

## Integration Points
`rust/Makefile` uses this file to build `bindings/bindings_generated.rs`. `rust/bindings/lib.rs` includes that generated file and re-exports it as the raw Rust ABI surface. The constant helper names are post-processed by the Makefile to remove the `RUST_CONST_HELPER_` prefix in generated Rust.

## Risks
Because this header controls the raw ABI visible to Rust, adding headers can expand compile time, expose unstable/private C APIs, or make bindgen sensitive to kernel configuration. Constant helpers must match C types exactly; mistakes can produce truncation or signedness bugs in safe wrappers. The line defining `RUST_CONST_HELPER_VM_MAYSHARE` maps to `VM_MAYEXEC`, so consumers must verify whether that is intentional before relying on it.

## Test/Build Signals
The primary signal is successful generation and compilation of `bindings/bindings_generated.rs` through the Rust Kbuild path. Failures typically appear as bindgen parse errors, missing C type definitions, mismatched constants, or Rust compile errors in crates that import `bindings::*`.
