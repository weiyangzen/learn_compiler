# Research: sources/linux/scripts/coccicheck

## Purpose
`coccicheck` is the kernel wrapper for running Coccinelle semantic patches (`*.cocci`) in online single-file mode or offline tree mode. It selects Coccinelle modes, constructs kernel include arguments, handles parallel execution, and reports guidance for patch submission.

## Important APIs/Data Structures
Key environment inputs are `SPATCH`, `SPFLAGS`, `MODE`, `COCCI`, `DEBUG_FILE`, `C`, `V`, `J`, `LINUXINCLUDE`, `srcroot`, `srctree`, and `KBUILD_EXTMOD`. Functions include `run_cmd_parmap()`, `run_cmd_old()`, `run_cmd()`, `kill_running()`, and `coccinelle()`.

## Control Flow
The script locates `spatch`, detects version and `--jobs` support, computes include options, chooses online or offline operation, sets parallelism, selects a default `report` mode, configures flags, and then either processes one specified `COCCI` file or all matching semantic patches under `scripts/coccinelle`. Each patch may be skipped if its declared `Requires:` version is newer than the installed Coccinelle.

## Dependencies
It depends on Bash, `spatch`, `which`, `grep`, `awk`, `sort`, `lscpu`, `getconf`, `find`, `sed`, and kernel build environment variables provided by make.

## Integration Points
Kernel `make coccicheck` and `make C=1/2 CHECK=scripts/coccicheck` use this wrapper. External module builds add `--patch $srctree`. Debug and profiling output can be controlled by `DEBUG_FILE` and `SPFLAGS`.

## Risks
The script uses unquoted variable expansions in several command paths and `eval` in the legacy parallel runner, so unusual paths or flags can be fragile. Parallel fallback must kill child `spatch` processes on interrupts. Version comparison relies on `sort -CV`, which assumes compatible version formatting.

## Test/Build Signals
Build signals are successful `spatch` invocation, explicit skip messages for unsupported semantic patches, and a nonzero exit on failed runs. Test cases should cover `MODE=report`, `MODE=patch`, `MODE=chain`, online `C=1/2`, `SPFLAGS=--profile`, `J=1`, and old Coccinelle without `--jobs`.
