# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/struct_ops_private_stack.c

## Purpose
This file tests private-stack support in struct_ops BPF programs on supported 64-bit architectures. It verifies successful private-stack execution, expected verifier failure for invalid private-stack use, and recursive private-stack behavior.

## Important APIs/data structures
It uses skeletons `struct_ops_private_stack`, `struct_ops_private_stack_fail`, and `struct_ops_private_stack_recur`. Important APIs are skeleton open/load, `bpf_map__attach_struct_ops`, `trigger_module_test_read`, and BSS result fields `val_i` and `val_j`.

## Control flow
On x86_64, aarch64, or powerpc64, `__test_struct_ops_private_stack()` runs three subtests. The success case loads and attaches struct_ops, triggers a module read, and checks `val_i == 3` and `val_j == 8`. The fail case expects skeleton load failure. The recursive case loads and attaches a recursive variant, triggers the module, and checks `val_j == 3`. Unsupported architectures skip.

## Dependencies
Dependencies include architecture support for private stacks, `bpf_testmod` trigger support, struct_ops kernel support, and generated skeletons.

## Integration points
The test integrates struct_ops attachment with module-triggered callbacks and BSS result reporting. It also acts as a verifier negative test for private-stack misuse.

## Risks
Architecture guards must match kernel feature support. Module trigger behavior and BSS outputs are tightly coupled to companion BPF code. The failure case expects load-time rejection.

## Test/build signals
Passing signals are success and recursive BSS values after `trigger_module_test_read(256)`, expected load failure for the fail skeleton, or a clean skip on unsupported architectures.
