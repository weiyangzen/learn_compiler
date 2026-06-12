# Research: sources/linux/tools/testing/selftests/drivers/net/lib/py/remote.py

## Purpose
This module is a small factory for remote endpoint backends. It converts a `REMOTE_TYPE` string into a concrete `remote_<kind>.Remote` class instance.

## Important APIs and Data Structures
The global `_modules` dictionary caches imported backend modules. `Remote(kind, args, src_path)` dynamically imports `..remote_<kind>` relative to this package and passes backend arguments plus the source directory path to the backend constructor.

## Control Flow
On first use of a kind, the module imports the backend with `importlib.import_module()`. It computes the directory containing the test source, then instantiates the backend class named `Remote`. Subsequent calls reuse the cached module.

## Dependencies
It depends on backend modules named according to the convention, currently `remote_netns.py` and `remote_ssh.py`. It also depends on callers passing a source path that can be joined with `/../` to locate deployable test artifacts.

## Integration Points
`NetDrvEpEnv` uses this factory after resolving environment or local netdevsim settings. Command wrappers call the resulting object's `cmd()` method when a host is supplied, and tests use `deploy()` for helper binaries.

## Risks
Invalid `REMOTE_TYPE` values fail at import time with a module error. The factory assumes every backend exposes a class called `Remote` with compatible constructor and methods. Path handling uses string concatenation rather than `Path`, but inputs are controlled by the harness.

## Test and Build Signals
Success is a backend object capable of `cmd()` and `deploy()`. Failures show up during environment construction before tests start. There is no build artifact.
