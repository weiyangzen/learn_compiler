# Research: sources/linux/tools/testing/selftests/cgroup/lib/libcgroup.mk

## Purpose
This make fragment wires the cgroup utility library into cgroup selftest builds. It centralizes the source, object path, include directory, clone3 helper dependency, and cleanup variable for tests that need `cgroup_util.c`.

## Important APIs/Data Structures
The main variables are `CGROUP_DIR`, `LIBCGROUP_C`, `LIBCGROUP_O`, `LIBCGROUP_O_DIRS`, `EXTRA_HDRS`, and `EXTRA_CLEAN`. It appends `-I$(CGROUP_DIR)/lib/include` to `CFLAGS`.

## Control Flow
The fragment computes the output object path from `lib/cgroup_util.c`, creates the corresponding output directory, and defines a pattern rule that compiles `$(CGROUP_DIR)/%.c` into `$(OUTPUT)/%.o`. The object rule depends on the clone3 selftest header and the output directory.

## Dependencies
It depends on the parent selftests make environment for `selfdir`, `OUTPUT`, `CC`, `CFLAGS`, `CPPFLAGS`, and `TARGET_ARCH`. It also requires `$(selfdir)/clone3/clone3_selftests.h` because `cgroup_util.c` uses clone3 wrappers.

## Integration Points
Cgroup test Makefiles can include this fragment and link `$(LIBCGROUP_O)` into generated test programs. `EXTRA_CLEAN` lets the broader kselftest cleanup remove the utility object.

## Risks
The directory list is derived through `dirname | uniq`, so unusual duplicate ordering could matter if more objects are added later. The rule assumes `OUTPUT` preserves the source subdirectory layout. Missing clone3 headers outside a full selftests tree will break the build.

## Test/Build Signals
The key signal is whether `$(OUTPUT)/lib/cgroup_util.o` is produced and linked into cgroup tests. Header or include-path problems appear at compile time; stale object cleanup is governed by `EXTRA_CLEAN`.
