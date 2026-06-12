# Research: sources/linux/tools/testing/selftests/lkdtm/Makefile

## Purpose
This Makefile turns the LKDTM regression matrix in `tests.txt` into one executable kselftest wrapper per LKDTM trigger. It also installs `tests.txt` and the stack entropy script as test assets/programs.

## Important APIs/Data Structures
The main kselftest variables are `TEST_FILES`, `TEST_PROGS`, and `TEST_GEN_PROGS`. `TEST_GEN_PROGS` is computed by reading the first field of each `tests.txt` line with `awk`, stripping leading `#` characters with `sed`, and prefixing each generated script path with `$(OUTPUT)/`.

## Control Flow
`all` depends on all generated LKDTM trigger wrappers. The pattern rule `$(OUTPUT)/%: run.sh tests.txt` installs `run.sh` with mode `0744` under each generated trigger name, so each generated script uses its own basename to select the LKDTM action.

## Dependencies
The file includes `../lib.mk` and depends on `awk`, `sed`, `install`, `run.sh`, and `tests.txt`. It relies on `lib.mk` for output directory handling and kselftest install/run mechanics.

## Integration Points
Generated scripts integrate `tests.txt` entries with `run.sh` lookup logic. `stack-entropy.sh` is a separate `TEST_PROGS` entry and is not generated from `tests.txt`.

## Risks
Malformed or duplicate first fields in `tests.txt` would generate bad or conflicting script names. Because commented tests still become generated wrappers, skip behavior depends on `run.sh` correctly re-reading the comment marker.

## Test/Build Signals
`make -C tools/testing/selftests/lkdtm` should produce wrapper scripts in `$(OUTPUT)`. Missing generated files indicate parsing or install-rule failures; runtime pass/fail behavior is determined by each wrapper invoking LKDTM through `run.sh`.
