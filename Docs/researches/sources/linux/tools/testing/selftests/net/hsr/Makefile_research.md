# Research: sources/linux/tools/testing/selftests/net/hsr/Makefile

## Purpose
Registers the HSR/PRP selftest scripts with the kselftest build/run harness.

## Important APIs/data structures
The file sets `top_srcdir`, lists `TEST_PROGS` as `hsr_ping.sh`, `hsr_redbox.sh`, `link_faults.sh`, and `prp_ping.sh`, adds `hsr_common.sh` to `TEST_FILES`, and includes `../../lib.mk`.

## Control flow
There is no runtime shell control flow. `lib.mk` consumes the variables during kselftest build/install/run phases and arranges executable scripts and support files.

## Dependencies
The Makefile depends on the kselftest `lib.mk` infrastructure and the sibling scripts named in `TEST_PROGS` and `TEST_FILES`.

## Integration points
It is the integration point between the HSR directory and the broader kselftest runner. `TEST_FILES` ensures shared helper code is installed with test programs.

## Risks
Adding a script without listing it here would prevent normal kselftest execution. Removing `hsr_common.sh` from `TEST_FILES` would break installed-script execution outside the source tree.

## Test/build signals
Build/install signal is that `make` under kselftest recognizes four HSR/PRP scripts as test programs and copies `hsr_common.sh` as support data.
