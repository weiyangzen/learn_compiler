# Research: sources/linux/tools/testing/selftests/bpf/ima_setup.sh

## Purpose
Sets up, runs, modifies, restores, loads policy for, and cleans up an IMA measurement test filesystem.

## Important APIs/data structures
Uses `IMA_POLICY_FILE=/sys/kernel/security/ima/policy`, `TEST_BINARY=/bin/true`, `SELFTESTS_VERBOSE`, and a temporary log file. Actions are `setup`, `cleanup`, `run`, `modify-bin`, `restore-bin`, and `load-policy`.

## Control flow
Setup creates a loopback ext2 image, mounts it, copies `/bin/true`, mounts securityfs if needed, and writes an IMA measure policy for the filesystem UUID. Run execs the copied binary. Modify appends bytes to it; restore truncates them. Load-policy writes the mounted policy file path into the IMA policy file. Cleanup detaches loop devices, unmounts, and removes the temp directory. A trap prints logs on failure when not verbose.

## Dependencies
Requires bash, dd, losetup, mkfs.ext2, mount/umount, blkid, securityfs, IMA policy write permissions, and root-like privileges.

## Integration points
Used by BPF IMA selftests to create a controlled measured binary and policy environment.

## Risks
Loop device cleanup and unmount ordering are fragile under failures. The script writes kernel IMA policy and mounts filesystems, so it must run in an isolated privileged test environment.

## Test/build signals
Successful actions exit zero; setup leaves a mounted image with copied binary and policy_test file, and cleanup removes the temporary environment.
