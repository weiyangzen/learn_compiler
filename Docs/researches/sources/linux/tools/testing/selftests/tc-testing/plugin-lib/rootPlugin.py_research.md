# Research: sources/linux/tools/testing/selftests/tc-testing/plugin-lib/rootPlugin.py

## Purpose
`rootPlugin.py` enforces root privileges for tc-testing runs. Many tc and namespace operations require elevated permissions, so this plugin fails early if the runner lacks them.

## Important APIs/Data Structures
Class `SubPlugin(TdcPlugin)` overrides `__init__()` and `pre_suite()`. It uses `os.geteuid()` and prints errors to `sys.stderr`.

## Control Flow
During `pre_suite()`, the plugin calls the base hook, checks effective uid, and exits with status `1` if the process is not root.

## Dependencies
It depends on Python `os` and `sys`, `TdcPlugin`, and `tdc_config` import side effects.

## Integration Points
This plugin is intended to be loaded before test cases run, preventing later tc/ip/netns commands from failing with less clear permission errors.

## Risks
It exits the whole process rather than returning a kselftest skip code or structured tdc result. Environments with capabilities but nonzero euid are rejected even if they could run a subset of tests.

## Test/Build Signals
A root run proceeds silently except verbose base output. A non-root run prints `This script must be run with root privileges` and exits.
