# Research: sources/linux/scripts/kconfig/tests/conftest.py

## Purpose
`conftest.py` provides the shared pytest fixture and runner API for Kconfig unit tests.

## Important APIs/Data Structures
`CONF_PATH` points to `scripts/kconfig/conf`. Class `Conf` stores retcode, stdout, stderr, and generated config text. Runner methods include `oldaskconfig()`, `oldconfig()`, `olddefconfig()`, `defconfig()`, all*config wrappers, `randconfig()`, `savedefconfig()`, and `listnewconfig()`. Checker methods compare config/stdout/stderr by contains or exact match.

## Control Flow
`_run_conf()` builds a command, creates a temporary working directory, optionally copies `.config`, overrides `srctree`, clears `KCONFIG_DEFCONFIG_LIST`, starts `conf`, optionally feeds keys or blank lines for interactive modes, captures output, reads the output config, prints debug logs, and returns the exit status.

## Dependencies
It depends on pytest, subprocess, tempfile, shutil, the built `scripts/kconfig/conf` binary, and expected artifact files next to each test package.

## Integration Points
Each Kconfig test module receives a module-scoped `conf` fixture. The fixture isolates generated configs in temporary directories while mapping `srctree` to the test directory.

## Risks
The default mutable `extra_env={}` argument can retain mutations if reused unexpectedly. Interactive mode relies on repeatedly sending newlines until process exit, so hangs indicate prompt or stdin handling regressions.

## Test/Build Signals
Pass signal is pytest collecting the fixture and all test modules successfully running the `conf` binary with captured output.
