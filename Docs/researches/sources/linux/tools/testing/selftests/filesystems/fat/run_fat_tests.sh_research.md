# Research: sources/linux/tools/testing/selftests/filesystems/fat/run_fat_tests.sh

## Purpose
This script runs FAT-specific rename-exchange tests on a temporary 1 MiB vfat loopback image.

## Important APIs/Data Structures
Key shell variables are `BASE_DIR`, `TMP_DIR`, `IMG_PATH`, and `MNT_PATH`. Functions include `create_loopback`, `mount_image`, `rename_exchange_test`, `rename_exchange_subdir_test`, `unmount_image`, and `cleanup`.

## Control Flow
The script creates an image, formats it with `mkfs.vfat`, mounts it with `sudo mount -o loop`, writes test files, invokes `rename_exchange`, syncs the mount, checks swapped content with `grep`, repeats for a subdirectory target, unmounts, and exits zero. A trap cleans up on signal or normal exit.

## Dependencies
It depends on bash, `truncate`, `mkfs.vfat`, `mountpoint`, `sudo`, loop mounts, `sync -f`, `tee`, `grep`, and the built `rename_exchange` helper.

## Integration Points
The FAT Makefile exposes this script through `TEST_PROGS`; it consumes the helper built by `TEST_GEN_PROGS_EXTENDED`.

## Risks
The script requires privilege through sudo and assumes vfat tooling is installed. `set -euo pipefail` makes any missing dependency a hard test failure.

## Test/Build Signals
Successful execution exits zero after both same-directory and subdirectory exchange checks pass.
