# Research: sources/llvm-project/cross-project-tests/lit.cfg.py

## Purpose

`cross-project-tests/lit.cfg.py` is the top-level lit configuration for LLVM cross-project tests. It defines the test format, substitutions, tool discovery, debugger feature detection, Dexter setup, platform gates, and target-registration features used by subdirectories.

## Important APIs/Data Structures

- `config.name`, `config.test_format`, `config.suffixes`, roots, and excludes define suite discovery.
- `ToolSubst` entries create `%test_debuginfo`, `%llvm_src_root`, `%llvm_tools_dir`, `%cdb`, `%dexter`, and related substitutions.
- Helper functions include `get_required_attr`, `check_dexter_requirements`, `configure_dexter_substitutions`, `can_target_host`, debugger version probes, and dbgeng probes.
- `config.available_features` records tools, platforms, debuggers, targets, build modes, and compatibility flags.

## Control Flow

The file initializes the suite, installs default substitutions, configures MSVC-specific environment and CDB support, enables clang/lld substitutions, detects compiler-rt and LLVM tools, validates Dexter requirements, adds debugger compatibility features, detects GDB/LLDB/dbgeng versions, applies Darwin SDK handling, and finally adds `<arch>-registered-target` features for every configured target.

## Dependencies

It depends on lit, `lit.llvm.llvm_config`, Python `packaging` and `importlib.metadata` for requirement/version checks, host tools such as clang, lld, LLDB, GDB, and Windows dbgeng when relevant. It also consumes CMake-generated config attributes like source roots, object roots, enabled projects, targets, and triples.

## Integration Points

Every cross-project subdirectory inherits this configuration. Local configs rely on features such as `clang`, `lldb`, `llvm-ar`, `msvc`, `dexter`, `has-gdb`, `lldb-formatters-compatibility`, and registered target names. Tool substitutions from this file are embedded in RUN lines across debug-info, DTLTO, intrinsic-header, objdump, and veclib tests.

## Risks

Feature detection is host-sensitive and can skip coverage when tools or Python packages are unavailable. Version parsing for debuggers is format-dependent. MSVC and Darwin paths have platform-specific assumptions. A wrong required attribute is fatal and prevents test discovery.

## Test/Build Signals

Useful signals include lit reporting the `cross-project-tests` suite, expected tool substitutions resolving, feature names appearing for configured targets, and clear stderr messages when GDB/LLDB/Dexter requirements are missing or incompatible.
