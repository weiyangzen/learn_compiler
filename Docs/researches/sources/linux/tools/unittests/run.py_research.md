# Research: sources/linux/tools/unittests/run.py

## Purpose
`run.py` is the top-level Python unittest discovery runner for the tools unittests directory.

## Important APIs/Data Structures
It computes `TOOLS_DIR`, prepends it to `sys.path`, imports `TestUnits` from `lib.python.unittest_helper`, and uses `unittest.TestLoader().discover()`.

## Control Flow
When executed as `__main__`, it discovers `test*.py` files under `tools/unittests`, creates a suite, and passes it to `TestUnits().run("", suite=suite)`.

## Dependencies
It depends on Python 3, the standard `unittest` module, the local `lib/python/unittest_helper.py`, and importable test modules under `tools/unittests`.

## Integration Points
This is the common command for running all Python unit tests in this subset, including tokenizer, CMatch, kernel-doc parser, and YAML schema tests.

## Risks
Discovery imports test modules, and some modules dynamically create tests at import time. Missing optional packages such as `jsonschema` may skip only schema validation, but missing required local parser modules will fail discovery.

## Test/Build Signals
The executable script itself has no build step. Successful execution is a zero exit from the `TestUnits` runner after discovered suites pass.
