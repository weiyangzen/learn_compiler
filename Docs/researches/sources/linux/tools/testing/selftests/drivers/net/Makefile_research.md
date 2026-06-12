# Research: sources/linux/tools/testing/selftests/drivers/net/Makefile

## Purpose
registers the top-level driver networking selftests, generated helper binaries, Python tests, and network-driver subdirectories with the kselftest build system.

## Important APIs/Data Structures
- Make variables: `CFLAGS += $(KHDR_INCLUDES)`, `TEST_INCLUDES := $(wildcard lib/py/*.py) \`, `TEST_GEN_FILES := \`, `TEST_PROGS := \`, `YNL_GEN_FILES := psp_responder`, `TEST_GEN_FILES += $(YNL_GEN_FILES)`, `include ../../lib.mk`, `YNL_GENS := psp`, `include ../../net/ynl.mk`.

## Control Flow
The kselftest build includes this Makefile, expands the test and helper variables, builds generated binaries or objects, installs listed scripts/data files, and passes control to included common rules.

## Dependencies
- `ping`
- `ynl`
- `CFLAGS += $(KHDR_INCLUDES)`
- `TEST_INCLUDES := $(wildcard lib/py/*.py) \`
- `TEST_GEN_FILES := \`
- `TEST_PROGS := \`
- `YNL_GEN_FILES := psp_responder`
- `TEST_GEN_FILES += $(YNL_GEN_FILES)`
- `include ../../lib.mk`
- `YNL_GENS := psp`
- `include ../../net/ynl.mk`

## Integration Points
Integrates with kselftest common Makefile rules and controls what downstream selftest runners build, install, and execute for this directory.

## Risks
Top-level network selftest registration is sensitive to helper naming, generated YNL dependencies, and install lists; omitting a helper can make runtime tests fail after a successful build.

## Test/Build Signals
Build signal is `make -C tools/testing/selftests ...` including this directory and installing every listed `TEST_PROGS`, `TEST_FILES`, `TEST_GEN_FILES`, and `TEST_INCLUDES` entry.
