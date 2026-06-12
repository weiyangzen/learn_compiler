# Research: sources/linux/tools/testing/selftests/gen_kselftest_tar.sh

## Purpose
Generates a kselftest install tree and archives it in a selected tar compression format.

## Important APIs/Data Structures
Defines `main()`, maps format arguments `tar`, `targz`, `tarbz2`, and `tarxz` to tar option strings and filename extensions, and uses `kselftest_install` staging directories.

## Control Flow
Chooses compression, creates `kselftest_install/kselftest`, runs `./kselftest_install.sh` into it, creates the archive from the staging parent, prints status, and removes the staging directory.

## Dependencies
Requires bash, tar with gzip/bzip2/xz support as selected, and executable `kselftest_install.sh` in the current directory.

## Integration Points
Utility script for packaging kselftest outputs, though it recommends `make gen_tar`.

## Risks
Uses `pwd` as destination and removes the staging directory unconditionally. Unknown format exits before staging.

## Test/Build Signals
Success prints `Kselftest archive kselftest<ext> created!`; invalid formats print an error and exit `1`.
