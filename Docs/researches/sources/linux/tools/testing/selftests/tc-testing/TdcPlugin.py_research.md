# Research: sources/linux/tools/testing/selftests/tc-testing/TdcPlugin.py

## Purpose
`TdcPlugin.py` defines the base plugin interface for the tc-testing Python harness. It provides no-op lifecycle hooks and common argument storage so plugin subclasses can alter suite setup, case setup, command execution, and command-line options.

## Important APIs/Data Structures
Class `TdcPlugin` defines `pre_suite()`, `post_suite()`, `pre_case()`, `post_case()`, `pre_execute()`, `post_execute()`, `adjust_command()`, `add_args()`, and `check_args()`. It stores `testcount`, `testlist`, `argparser`, `args.caseinfo`, and `args.test_skip`.

## Control Flow
Subclasses call `super()` from lifecycle methods. The base methods mostly emit verbose diagnostics when `args.verbose > 1`, record current test data, and return commands or parsers unchanged.

## Dependencies
The file has no imports and relies on subclasses setting `self.sub_class` before `TdcPlugin.__init__()` prints it. It also assumes `check_args()` runs before hooks that access `self.args`.

## Integration Points
Plugins in `plugin-lib` inherit from this class. The tdc runner calls these hooks around suite, case, and command stages, allowing namespace, root, scapy, and valgrind behavior to be layered onto the same test definitions.

## Risks
The base class is permissive and does not enforce hook signatures beyond Python method names. Missing `self.sub_class` or `self.args` setup can produce runtime failures. Broad hook invocation means every plugin may be called at every stage even when irrelevant.

## Test/Build Signals
Import success and plugin initialization messages indicate basic wiring. Functional validation comes from running tdc with plugins that exercise each hook.
