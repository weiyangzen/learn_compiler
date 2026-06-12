# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/verifier.c

## Purpose
Acts as the central harness for a large set of verifier selftests generated as skeletons, mirroring classic verifier coverage while running through libbpf/test-loader infrastructure.

## Important APIs/Data Structures
Includes many `verifier_*.skel.h` headers, `irq.skel.h`, `struct test_loader`, `skel_elf_bytes_fn`, `pre_execution_cb`, and `struct test_val`. Uses `cap_disable_effective`, `cap_enable_effective`, `test_loader__run_subtests`, `RUN`, `RUN_TESTS`, and map initialization helpers.

## Control Flow
Most `test_verifier_*` functions call `run_tests_aux()` with the matching skeleton ELF bytes. `run_tests_aux()` drops effective `CAP_SYS_ADMIN`, runs subtests through `test_loader`, then restores capabilities. Special cases initialize array maps before running `verifier_array_access` and `verifier_value_ptr_arith`.

## Dependencies
Depends on `test_progs.h`, `cap_helpers.h`, the test-loader framework, and every included verifier skeleton.

## Integration Points
Integrates generated verifier object files with selftest naming, subtest discovery, capability management, and pre-execution map seeding.

## Risks
The harness is broad and depends on skeleton names matching exported ELF-byte functions. Capability restore failures could affect later tests. Map initialization is name sensitive and will fail if BPF map names change.

## Test/Build Signals
Success is reported through each generated verifier subtest. Additional signals include successful capability drop/restore and successful seeding of `map_array_ro` and `map_array_48b` for the map-access suites.
