# Research: sources/linux/tools/testing/selftests/kselftest_install.sh

## Purpose
`kselftest_install.sh` is a convenience installer for the selftests tree. It verifies it is run from the selftests top-level directory and delegates installation to `make install` with `KSFT_INSTALL_PATH` set.

## Important APIs/data structures
The script has a single `main()` function. It computes `base_dir=\`pwd\`` and defaults `install_dir` to `$base_dir/kselftest_install`. It accepts zero or one positional install directory and exports the destination to make as `KSFT_INSTALL_PATH="$install_dir"`.

## Control flow
`main()` checks that `basename "$base_dir"` is `selftests`. With no argument it prints and uses the default install path. With an argument it requires the directory to already exist, prints the selected path, and then runs `KSFT_INSTALL_PATH="$install_dir" make install`.

## Dependencies
The script depends on Bash, `pwd`, `basename`, a configured selftests Makefile in the current directory, and a writable existing destination when an explicit directory is supplied.

## Integration points
It is a front door into the standard selftests install target. It does not enumerate tests itself; all install behavior comes from the Makefiles included by each selftest directory.

## Risks
It refuses to run outside a directory literally named `selftests`, so wrapper scripts must `cd` first. Explicit destinations must pre-exist; this prevents accidental creation but can surprise callers. Errors from `make install` propagate because there is no recovery path.

## Test/build signals
Success is `make install` completing with `KSFT_INSTALL_PATH` set to the chosen directory. Early failures print a usage-style message and exit with status 1.
