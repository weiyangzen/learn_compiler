# Research: sources/linux/tools/testing/selftests/sparc64/drivers/drivers_test.sh

## Purpose
This shell script prepares the sparc64 ADI module environment and runs the ADI driver selftest binary.

## Important APIs/data structures
- Sets `SRC_TREE=../../../../`.
- Defines `test_run`.
- Uses `insmod`, `modprobe -q -n`, `modprobe -q`, `rmmod`, and `./adi-test`.
- Tracks final status through `rc`.

## Control flow
`test_run` first tries to load a built `drivers/char/adi.ko` from the source tree. If it is not present, it performs a modprobe dry run to decide whether to skip, tries to load the installed module, reports ok/fail, runs `./adi-test`, and unloads `adi` afterward. The script exits with `rc`.

## Dependencies
It depends on shell utilities, module loading privileges, the ADI kernel module, and the `adi-test` binary in the current directory.

## Integration points
The sparc64 parent Makefile copies this script into the drivers output directory. `run.sh` enters `drivers` and invokes it.

## Risks
The script can print skip for missing modules but still proceeds to run `./adi-test`, which may fail if `/dev/adi` is absent. Module load/unload needs sufficient privileges and may be affected by already loaded modules.

## Test/build signals
Runtime signal is `adi: ok`, `adi: [SKIP]`, or `adi: [FAIL]`, plus the pass/fail output from `adi-test`. The script's exit code reflects module load failure through `rc`.
