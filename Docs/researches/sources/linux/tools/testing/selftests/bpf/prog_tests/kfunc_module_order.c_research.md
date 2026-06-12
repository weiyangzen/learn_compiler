# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kfunc_module_order.c

## Purpose
Verifies kfunc resolution remains correct when two test modules providing ordered kfuncs are loaded together.

## Important APIs/Data Structures
Uses `kfunc_module_order.skel.h`, module helpers `load_module()` and `unload_module()`, `bpf_prog_test_run_opts()`, and programs `call_kfunc_xy` and `call_kfunc_yx`.

## Control Flow
The test loads module X, then module Y, opens/loads the BPF skeleton, runs both programs with a dummy packet buffer, checks zero return values, destroys the skeleton, and unloads modules in reverse cleanup paths.

## Dependencies
Requires build artifacts `bpf_test_modorder_x.ko` and `bpf_test_modorder_y.ko`, module load permissions, kfunc BTF export, and generated skeleton.

## Integration Points
Covers module-provided kfunc discovery and ordering through libbpf/BTF resolution and BPF program execution.

## Risks
Module load failure aborts coverage. Cleanup must unload any loaded module on intermediate failure. Module symbol ordering changes are exactly what this test is intended to catch.

## Test/Build Signals
Passing signals are successful module loads, skeleton load, zero retval for both call orders, and module unloads.
