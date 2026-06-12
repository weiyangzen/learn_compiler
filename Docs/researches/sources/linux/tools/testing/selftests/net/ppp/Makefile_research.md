# Research: sources/linux/tools/testing/selftests/net/ppp/Makefile

## Purpose

This Makefile registers the PPP networking selftests with kselftest. It declares executable test programs for async PPP and PPPoE and ships shared helper/config files needed at runtime.

## Important APIs/Data Structures

- `top_srcdir` points back to the kernel source root.
- `TEST_PROGS` lists `ppp_async.sh` and `pppoe.sh`.
- `TEST_FILES` lists `ppp_common.sh` and `pppoe-server-options`.
- `include ../../lib.mk` imports the kselftest build/install rules.

## Control Flow

There is no custom build logic. The kselftest make infrastructure consumes `TEST_PROGS` as runnable scripts and `TEST_FILES` as support files when building or installing the test set.

## Dependencies

The Makefile depends on `../../lib.mk` and the named shell scripts/options file being present in the PPP selftest directory.

## Integration Points

It integrates the PPP directory into the broader `tools/testing/selftests/net` test collection. Installed test layouts preserve the helper script and PPPoE options so the executable tests can source or reference them by relative path.

## Risks

Adding a new PPP test without updating `TEST_PROGS` would leave it unrun by kselftest. Removing a support file from `TEST_FILES` can break installed-tree execution even if in-source execution still works.

## Test/Build Signals

Kselftest build/install output should include both PPP scripts as test programs and copy the common shell helper plus PPPoE options file. There are no object files or compiler flags in this Makefile.
