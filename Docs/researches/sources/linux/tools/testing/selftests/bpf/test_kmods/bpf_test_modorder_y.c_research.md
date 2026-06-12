# Research: sources/linux/tools/testing/selftests/bpf/test_kmods/bpf_test_modorder_y.c

## Purpose
This module mirrors the modorder X module with a separate kfunc, `bpf_test_modorder_rety()`. It supports tests that need multiple loaded modules exposing BPF-callable kfuncs.

## Important APIs/Data Structures
The module declares the kfunc with `__bpf_kfunc`, wraps it in a `BTF_KFUNCS` id set, and exposes that set through `struct btf_kfunc_id_set bpf_test_modorder_y_set` owned by `THIS_MODULE`.

## Control Flow
Initialization registers the kfunc id set. Exit is empty aside from the normal `module_exit()` hook, relying on module unload semantics for cleanup.

## Dependencies
It depends on Linux BPF/BTF module APIs and module BTF metadata. The build path is the `test_kmods` kbuild Makefile.

## Integration Points
It works with `bpf_test_modorder_x.c` to validate that BPF kfunc resolution handles multiple module providers consistently.

## Risks
The module is intentionally minimal, so registration failure is the primary risk. Tests may be sensitive to load order and to the exact function name.

## Test/Build Signals
Successful compilation and insertion indicate module-side readiness. BPF-side tests confirm that the Y function is discoverable and returns the expected module-specific value.
