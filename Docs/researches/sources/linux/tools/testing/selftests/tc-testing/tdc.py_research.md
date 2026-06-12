# Research: sources/linux/tools/testing/selftests/tc-testing/tdc.py

## Purpose
Main Traffic Control test driver. It loads TDC JSON case files, resolves command templates, manages plugins, executes setup/command/verify/teardown stages, and emits TAP or xUnit results.

## Important APIs/Data Structures
Important Python structures are `PluginMgr`, `PluginDependencyException`, `PluginMgrTestFail`, JSON test dictionaries, `TestResult`, and `TestSuiteReport`. Key functions include `exec_cmd`, `prepare_env`, `verify_by_json`, `run_one_test`, serial/multiprocess runners, test filtering, ID generation, and CLI argument construction.

## Control Flow
Startup checks Python version and file limits, builds argparse options, loads plugins, validates configured tool paths, gathers cases from files or directories, filters by category/id, checks duplicate IDs, randomizes per-case names, and then executes serial or up to four process workers. Each case expands `$NAMES`, runs plugin hooks around setup/execute/teardown, compares expected exit code, then verifies by regex or partial JSON matching.

## Dependencies
Depends on `tdc_config.py`, `tdc_helper.py`, `TdcPlugin`, `TdcResults`, plugin modules under plugin directories, Python `json/subprocess/multiprocessing`, and external commands such as `tc`, `ip`, namespace helpers, and scripts referenced by individual tests.

## Integration Points
Consumes all `tc-tests/**/*.json` files including the qdisc files in this work item. Plugins listed in a case `plugins.requires` field can alter commands and provide namespace/device setup. Output files are `test-results.tap` or `.xml` unless `--outfile` overrides them.

## Risks
The JSON dictionary matcher has fragile error branches, including references to names that are not in local scope on some failure paths. Shell execution is intentional but means malformed test JSON can run arbitrary commands in the test namespace. Multiprocessing relies on plugin objects being effectively global and caps worker count to four.

## Test/Build Signals
Useful signals are CLI exit codes: pass zero, fail one, skip four. Build is not compiled; runtime validation is `./tdc.py`, targeted `-f/-e/-c` runs, `--format tap/xunit`, and successful plugin pre/post-suite cleanup.
