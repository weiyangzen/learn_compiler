# Research: sources/llvm-project/lldb/test/lit.cfg.py

## Purpose

This is LLDB's top-level lit configuration. It gives lit a suite name and root paths when lit is pointed at `lldb/test` itself, while leaving most real behavior to subdirectory configurations.

## Important APIs and Data Structures

- `config.name = "lldb"` defines the top-level suite name.
- `config.test_source_root = os.path.dirname(__file__)` points at `lldb/test`.
- `config.test_exec_root = os.path.join(config.lldb_obj_root, "test")` points at the corresponding build-tree test root.

## Control Flow

The script imports `os`, `lit.formats`, and `llvm_config`, then sets only the suite name and roots. Its comment explains that subdirectory configurations override most options and that this file is not loaded when lit is invoked directly on a configured subdirectory.

## Dependencies

The only required generated value is `config.lldb_obj_root`, normally supplied by LLDB's lit site configuration. Functional behavior depends on child suites such as `Shell` and `Unit` for actual formats, suffixes, substitutions, and features.

## Integration Points

This file is the umbrella configuration for `lldb/test`. It provides a common source and execution root for top-level lit invocation, while `test/Shell/lit.cfg.py` and `test/Unit/lit.cfg.py` provide the actual test formats for their subtrees.

## Risks

Because this file does not define a test format or suffixes, invoking lit at the wrong level may produce confusing discovery behavior if subdirectory configs are not found. The comment notes that subdirectory invocation bypasses this file, so settings added here would not necessarily apply to normal suite-specific runs.

## Test and Build Signals

The main signal is lit recognizing the top-level suite as `lldb` and using the build-tree `lldb_obj_root/test` execution root. Most pass/fail signals come from sub-suite configs rather than this file.
