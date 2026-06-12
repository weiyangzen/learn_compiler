# Research: sources/linux/tools/testing/selftests/tc-testing/plugin-lib/nsPlugin.py

## Purpose
`nsPlugin.py` provides a tc-testing plugin that creates a network namespace and test devices for cases requiring isolated networking. It can use pyroute2 when available or fall back to batched `ip` commands.

## Important APIs/Data Structures
Class `SubPlugin(TdcPlugin)` implements suite/case hooks, `prepare_test()`, command adjustment, namespace create/destroy helpers, `_proc` cached `ip -b -` process, and keyword substitution through `Template` and `self.args.NAMES`. It optionally imports `pyroute2.netns` and `IPRoute`.

## Control Flow
For tests listing `nsPlugin` in `plugins`, `pre_case()` calls `prepare_test()`, which creates the namespace, veth pair, and dummy device, then waits for `/run/netns/<NS>`. `adjust_command()` wraps setup/execute/verify/teardown commands with `ip netns exec <NS>`. `post_case()` destroys the namespace, and `post_suite()` deletes all netns entries as leak cleanup.

## Dependencies
It depends on `TdcPlugin`, `tdc_config` variables including `NAMES` and `ENVIR`, iproute2, root privileges, optional pyroute2, `/run/netns`, and kernel netns/veth/dummy support.

## Integration Points
The plugin is used by tc test cases that need an isolated namespace. It cooperates with other plugins by returning adjusted commands rather than executing the main test command itself.

## Risks
`post_suite()` runs `$IP -a netns del`, which is broad cleanup and can remove namespaces beyond the current test naming scheme. The cached `ip -b -` process must remain healthy or later batched commands fail. Fallback command construction assumes configured names do not require shell escaping.

## Test/Build Signals
Verbose output shows hook execution. Runtime pass requires namespace creation, device visibility, command wrapping, and teardown without leaked namespaces.
