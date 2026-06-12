# Research: sources/gcc/libgrust/rustc-lib/core/tests/lib.rs

## Purpose
This file is the crate root for the `rustc-lib/core/tests` suite. Its job is not runtime logic but test-harness assembly: it enables the unstable features required by the tests and registers the per-topic modules that make up the suite.

## Important APIs and Data Structures
The important "APIs" here are crate-level feature gates and module declarations. It enables features such as `dec2flt`, `flt2dec`, `once_cell`, `try_find`, `step_trait`, `trusted_len`, `iter_advance_by`, and many other unstable internals used across the test tree. It also declares `extern crate test;`, exposing benchmark support and `test::Bencher` to submodules.

## Control Flow
There is no runtime control flow in this file. Compilation proceeds by applying the listed feature gates, loading `extern crate test`, and then compiling each `mod ...;` entry into the crate, including the listed subset modules like `hash`, `intrinsics`, `iter`, `lazy`, `mem`, `nonzero`, and `num`.

## Dependencies
This file depends on the compiler's unstable feature system and the `test` crate. It is the source of build-time configuration for every listed test file.

## Integration Points
Every report in this work item traces back to this file because it is the point where the modules are wired into one test crate. In particular, iterator, float-conversion, nonzero, lazy, and hashing tests all rely on feature gates declared here.

## Risks
The main risk is feature drift. If upstream feature names, required gates, or test-crate capabilities change, many downstream files will stop compiling even if their local logic is unchanged. Because this file is centralized, mistakes here break wide swaths of the suite.

## Test/Build Signals
The strongest signal is build success of the whole test crate. There are no local `#[test]` functions, so failures manifest as compile errors or missing-module errors rather than runtime assertions.
