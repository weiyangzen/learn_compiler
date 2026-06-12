# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/atomic_bounds.c

## Purpose

`atomic_bounds.c` is a load-only verifier regression test for BPF atomic bounds behavior. It succeeds if the `atomic_bounds` skeleton opens and loads.

## Important APIs and Data Structures

The test uses `atomic_bounds.skel.h`, `atomic_bounds__open_and_load()`, and `atomic_bounds__destroy()`. It uses the legacy `CHECK` macro from `test_progs.h` and keeps a local `duration` variable for compatibility with older CHECK patterns.

## Control flow

`test_atomic_bounds()` opens and loads the skeleton. If loading fails, it reports a `skel_load` failure and returns; otherwise it immediately destroys the skeleton.

## Dependencies

The file depends on the generated BPF skeleton and `test_progs.h`. The underlying BPF object encodes the atomic bounds verifier cases.

## Integration points

This wrapper plugs the BPF-side atomic bounds program into the prog-test suite. It is intended to catch verifier regressions during program load rather than runtime data mismatches.

## Risks

The C file does not inspect logs or run programs, so diagnostic detail depends on harness output from skeleton loading. Any behavioral change in the BPF object requires checking the paired source, not this wrapper alone.

## Test and Build Signals

Build success requires `atomic_bounds.skel.h`. Runtime pass means the skeleton loads successfully; failure indicates verifier rejection, skeleton open failure, or missing generated artifacts.
