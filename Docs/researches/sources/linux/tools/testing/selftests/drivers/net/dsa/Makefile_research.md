# Research: sources/linux/tools/testing/selftests/drivers/net/dsa/Makefile

## Purpose
registers DSA driver selftest wrappers that reuse generic net forwarding tests under DSA-specific forwarding configuration.

## Important APIs/Data Structures
- Make variables: `TEST_PROGS := \`, `TEST_FILES := \`, `TEST_INCLUDES := \`, `include ../../../lib.mk`.

## Control Flow
The kselftest build includes this Makefile, expands the test and helper variables, builds generated binaries or objects, installs listed scripts/data files, and passes control to included common rules.

## Dependencies
- `TEST_PROGS := \`
- `TEST_FILES := \`
- `TEST_INCLUDES := \`
- `include ../../../lib.mk`

## Integration Points
Integrates with kselftest common Makefile rules and controls what downstream selftest runners build, install, and execute for this directory.

## Risks
DSA wrappers depend on a real DSA-capable topology and the generic forwarding tests being available at the expected relative path; failures may reflect hardware topology or forwarding config rather than wrapper logic.

## Test/Build Signals
Build signal is `make -C tools/testing/selftests ...` including this directory and installing every listed `TEST_PROGS`, `TEST_FILES`, `TEST_GEN_FILES`, and `TEST_INCLUDES` entry.
