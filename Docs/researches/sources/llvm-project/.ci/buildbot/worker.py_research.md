# Research: sources/llvm-project/.ci/buildbot/worker.py

## Purpose

This module provides reusable boilerplate for LLVM scripted Buildbot workers. It centralizes build-step reporting, command execution, platform diagnostics, checkout handling, clobber/clean decisions, and a `Worker` context object used by individual builder scripts.

## Important APIs/Data Structures

Key functions are `shjoin`, `report`, `report_list`, `report_platform`, `run_command`, `rmtree`, `try_delete`, `checkout`, `convert_bool`, `relative_if_possible`, and the `step` context manager. The `Worker` class wraps command helpers and stores parsed args, clean/clobber state, workdir, job count, cache file, and LLVM source root. The top-level `run(...)` context manager is the primary API for builder scripts.

## Control Flow

`run(...)` normalizes script/source paths, creates or extends an `argparse` parser, reads Buildbot environment defaults, validates cache-file input, and decides whether to clean, clobber, or incrementally reuse build artifacts. It emits platform information, changes out of possibly deletable directories, removes requested paths as needed, creates the workdir, snapshots the builder script and cache file for future change detection, sets `NINJA_STATUS`, then yields a configured `Worker`.

## Dependencies

It uses only Python standard-library modules: `argparse`, `filecmp`, `os`, `stat`, `pathlib`, `re`, `shlex`, `shutil`, `subprocess`, `sys`, `traceback`, `platform`, `multiprocessing`, and `contextlib`. External tools are invoked through subprocesses: `git`, `cmake`, `ninja`, `sphinx-build`, `doxygen`, `gcc`, `ld`, `llvm-config`, `clang`, `ld.lld`, and optionally `ccache`.

## Integration Points

Builder scripts import this module and wrap their work in `with run(__file__, llvmsrcroot, ...) as worker:`. Buildbot-specific annotations are emitted via `@@@BUILD_STEP ...@@@`, `@@@HALT_ON_FAILURE@@@`, `@@@STEP_FAILURE@@@`, and `@@@STEP_EXCEPTION@@@`. Environment variables such as `BUILDBOT_CLEAN`, `BUILDBOT_CLOBBER`, `BUILDBOT_CLEAN_OBJ`, and `BUILDBOT_JOBS` influence behavior.

## Risks

`checkout()` intentionally stashes and clears all repository changes, so it must be used only on Buildbot-controlled source paths. The workdir safety check prevents deleting the source tree, but clobber paths are still powerful. `Worker.rmtree` and `Worker.try_delete` appear to forward `*kwargs` incorrectly instead of `**kwargs`, which would matter if callers supplied keyword arguments. `run_command` uses `subprocess.check_call`, so failures rely on `step` contexts for readable reporting.

## Test/Build Signals

There is no listed unit test for this module. Signals come from Buildbot runs successfully producing platform-info steps, correct clean/clobber behavior, reproducible workdir snapshots, and meaningful failure annotations. Local scripts can validate parser behavior by invoking builders with `--workdir`, `--jobs`, `--clean`, and `--incremental`.
