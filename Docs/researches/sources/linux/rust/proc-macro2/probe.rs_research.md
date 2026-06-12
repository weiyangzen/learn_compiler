# Research: sources/linux/rust/proc-macro2/probe.rs

## Purpose
This file is the conditional module dispatcher for small compile probes that check which `proc_macro::Span` APIs the current toolchain supports.

## Important APIs/data structures
It exposes three crate-private modules when their corresponding cfgs are set: `proc_macro_span`, `proc_macro_span_file`, and `proc_macro_span_location`.

## Control flow
There is no runtime control flow. Module inclusion is entirely compile-time cfg selection.

## Dependencies
The file depends only on the sibling probe files. It has `#![allow(dead_code)]` because the probe modules exist to validate compiler APIs and may be referenced conditionally.

## Integration points
`wrapper.rs` imports these probe modules to call stable or unstable span methods only when a build script has proven they compile. This avoids hard-coding assumptions about the exact compiler API surface.

## Risks
Incorrect cfgs can expose calls to unavailable compiler APIs or hide available functionality. Because this file is just a dispatcher, most risk is in the build script or probe source compatibility.

## Test/build signals
The build itself is the signal: if the relevant probe module fails to compile, the corresponding cfg should not be enabled. `lib.rs` also contains a compile error for nightly testing when span probing unexpectedly fails.
