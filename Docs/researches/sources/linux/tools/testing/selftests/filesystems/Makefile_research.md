# Research: sources/linux/tools/testing/selftests/filesystems/Makefile

## Purpose
Top-level filesystem selftest build list for several generated programs.

## Important APIs/Data Structures
Adds kernel header includes, sets `TEST_GEN_PROGS := devpts_pts file_stressor anon_inode_test kernfs_test fclog`, sets `TEST_GEN_PROGS_EXTENDED := dnotify_test`, and includes `../lib.mk`.

## Control Flow
The Makefile builds core filesystem test binaries and an extended dnotify utility/test not necessarily run by default.

## Dependencies
Requires compiler, kernel headers, and source files for listed programs.

## Integration Points
Groups filesystem selftests and stages common binaries for the kselftest filesystem target.

## Risks
Only files listed here are covered; subdirectories such as binderfs and empty_mntns have their own Makefiles.

## Test/Build Signals
Build success produces the listed generated programs; runtime signals are per binary.
