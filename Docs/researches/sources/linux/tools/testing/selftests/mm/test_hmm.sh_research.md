# Research: sources/linux/tools/testing/selftests/mm/test_hmm.sh

## Purpose
This wrapper loads the `test_hmm` kernel module and runs the userspace `hmm-tests` smoke suite. It optionally passes two SPM device address parameters to the module.

## Important APIs/data structures
Key variables are `TEST_NAME="test_hmm"`, `DRIVER="test_hmm"`, `exitcode=1`, and `ksft_skip=4`. Functions include `check_test_requirements()`, `load_driver()`, `unload_driver()`, `run_smoke()`, `usage()`, and `run_test()`.

## Control flow
The script first checks root privileges, `modprobe`, and module availability through `modinfo test_hmm`. `run_test()` accepts only `smoke` with optional two address arguments. The smoke path loads the module, runs `hmm-tests` from the script directory, then unloads the module.

## Dependencies
It depends on bash, root access, `modprobe`, `modinfo`, a kernel built with `CONFIG_TEST_HMM=m`, the `test_hmm` module, and the sibling `hmm-tests` binary.

## Integration points
`run_vmtests.sh` calls `bash ./test_hmm.sh smoke` under the `hmm` category. The wrapper bridges kselftest orchestration to the HMM test kernel module and userspace test binary.

## Risks
The module unload is not protected by a trap, so an interrupted or crashing `hmm-tests` run can leave `test_hmm` loaded. Argument validation only checks count for the SPM form, not address syntax. All failures in the child binary flow through the shell's final exit behavior.

## Test/build signals
Skip code 4 indicates missing root, missing modprobe, or unavailable `CONFIG_TEST_HMM=m`. A successful smoke run loads the module, runs `hmm-tests`, unloads the module, and exits 0. Module load or test failures produce nonzero script status.
