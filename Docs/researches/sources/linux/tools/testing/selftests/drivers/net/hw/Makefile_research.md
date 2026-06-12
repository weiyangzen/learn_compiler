# Research: sources/linux/tools/testing/selftests/drivers/net/hw/Makefile

## Purpose
registers hardware networking selftests, generated YNL clients, C helpers, Python tests, shell tests, and BPF objects for installation and build.

## Important APIs/Data Structures
- Make variables: `TEST_GEN_FILES := \`, `TEST_PROGS = \`, `TEST_FILES := \`, `TEST_INCLUDES := \`, `YNL_GEN_FILES := \`, `TEST_GEN_FILES += $(YNL_GEN_FILES)`, `TEST_GEN_FILES += $(patsubst %.c,%.o,$(wildcard *.bpf.c))`, `include ../../../lib.mk`, `YNL_GENS := \`, `include ../../../net/ynl.mk`.

## Control Flow
The kselftest build includes this Makefile, expands the test and helper variables, builds generated binaries or objects, installs listed scripts/data files, and passes control to included common rules.

## Dependencies
- `ethtool`
- `devlink`
- `io_uring`
- `xfrm`
- `vxlan`
- `ynl`
- `TEST_GEN_FILES := \`
- `TEST_PROGS = \`
- `TEST_FILES := \`
- `TEST_INCLUDES := \`
- `YNL_GEN_FILES := \`
- `TEST_GEN_FILES += $(YNL_GEN_FILES)`
- `TEST_GEN_FILES += $(patsubst %.c,%.o,$(wildcard *.bpf.c))`
- `include ../../../lib.mk`

## Integration Points
Integrates with kselftest common Makefile rules and controls what downstream selftest runners build, install, and execute for this directory.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail.

## Test/Build Signals
Build signal is `make -C tools/testing/selftests ...` including this directory and installing every listed `TEST_PROGS`, `TEST_FILES`, `TEST_GEN_FILES`, and `TEST_INCLUDES` entry.
