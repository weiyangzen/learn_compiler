# Research: sources/llvm-project/.ci/compute_projects_test.py

## Purpose

This unittest module validates `compute_projects.py` policy decisions for modified paths, platform exclusions, runtime handling, meta-project mapping, and generated environment variable strings.

## Important APIs/Data Structures

The test class `TestComputeProjects(unittest.TestCase)` calls `compute_projects.get_env_variables(...)` and asserts individual dictionary fields: `projects_to_build`, `project_check_targets`, `runtimes_to_build`, `runtimes_check_targets`, `runtimes_check_targets_needs_reconfig`, and sometimes `enable_cir`. Test data is expressed as representative modified file paths and platform strings.

## Control Flow

Each test constructs a small changed-file list, invokes `get_env_variables`, and checks exact semicolon-separated or space-separated output. Cases cover primary projects, invalid/top-level files, runtimes, skipped docs/GN paths, `.ci` changes, premerge workflow changes, third-party changes, lit meta-project changes, platform-specific Windows and Darwin exclusions, and LLDB runtime dependencies.

## Dependencies

The module depends on Python `unittest` and the adjacent `compute_projects` module. It does not use external services or filesystem fixtures. The exact expected strings depend on sorted output from `compute_projects.py`, so these tests also lock down deterministic ordering.

## Integration Points

This file is the main regression suite for the premerge project-selection contract. It is intended to be run from `.ci` or with that directory on `PYTHONPATH`, because it imports `compute_projects` directly. Its expected values correspond to CMake and ninja inputs consumed by the monolithic CI scripts.

## Risks

The tests intentionally assert exact strings, which is useful for policy stability but makes legitimate policy updates require broad expected-output edits. There are two `test_lldb` definitions in the file; Python unittest will keep the latter method definition, so the earlier same-named method is shadowed. Gaps remain for malformed paths, unknown platforms, and every possible meta-project overlap.

## Test/Build Signals

Run with `python -m unittest compute_projects_test.py` from `.ci` or equivalent import setup. Passing tests indicate that project/runtime selection policy remains stable for the covered CI scenarios. Failures usually signal changed dependency maps, check target names, platform exclusions, or pseudo-project handling.
