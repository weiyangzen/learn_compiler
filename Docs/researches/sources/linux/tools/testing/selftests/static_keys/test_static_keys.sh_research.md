# Research: sources/linux/tools/testing/selftests/static_keys/test_static_keys.sh

## Purpose
This script loads kernel module tests for static keys and reports whether the module-based test ran successfully.

## Important APIs/data structures
- Sets `ksft_skip=4`.
- Uses `/sbin/modprobe -q -n` to probe `test_static_key_base` and `test_static_keys`.
- Uses `/sbin/modprobe -q` to load modules and `/sbin/modprobe -q -r` to remove them.

## Control flow
The script first dry-runs both module loads and exits skip if either is missing. It then loads `test_static_key_base`; if successful it loads `test_static_keys`, prints `static_keys: ok` on success, and removes modules. Failures print `static_keys: [FAIL]` and exit failure for base-module load failure.

## Dependencies
It depends on modprobe, module loading privileges, and the two kernel test modules being built or installed.

## Integration points
The static_keys Makefile registers this script as the only test program. The script exercises in-kernel static key test modules rather than userspace code.

## Risks
Module load state can be affected by prior runs. Some failure paths print failure but do not explicitly exit nonzero after a secondary module load failure, so kselftest status may depend on shell fallthrough behavior.

## Test/build signals
Runtime success prints `static_keys: ok`. Missing modules exit with kselftest skip code 4. Load failures print `[FAIL]`.
