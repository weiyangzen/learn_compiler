# Research: sources/linux/tools/testing/selftests/tc-testing/creating-plugins/AddingPlugins.txt

## Purpose
This document explains how to add plugins to the tc-testing `tdc` framework. It describes plugin responsibilities, lifecycle hooks, command adjustment points, and argument validation.

## Important APIs/Data Structures
The document specifies a subclass of `TdcPlugin` implementing `__init__`, `pre_suite`, `post_suite`, `pre_case`, `post_case`, `pre_execute`, `post_execute`, `adjust_command`, `add_args`, and `check_args`. It identifies command stages such as `pre`, `setup`, `command`, `verify`, `teardown`, and `post`.

## Control Flow
Plugins are called around suite setup/teardown, each test case, and individual command phases. `adjust_command()` receives a stage and command, returns a modified command, and can wrap or rewrite execution. `add_args()` extends the central parser, while `check_args()` validates parsed arguments.

## Dependencies
It depends on the Python tdc runner honoring these hook names and on `TdcPlugin.py` providing the base class. Plugin examples live under `plugin-lib`.

## Integration Points
The document is a contract for developers extending tc-testing. It aligns with root, namespace, scapy, and valgrind plugins.

## Risks
The documented stage name `command` differs from code paths that often use `execute`, so plugin authors must verify current runner semantics. The document contains guidance rather than enforcement; conflicting plugin arguments or hooks can still fail at runtime.

## Test/Build Signals
No direct test signal exists. A new plugin is validated by importing it, parsing its arguments, and running tdc cases that exercise its hooks.
