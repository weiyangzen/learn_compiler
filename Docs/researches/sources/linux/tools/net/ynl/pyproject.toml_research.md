# Research: sources/linux/tools/net/ynl/pyproject.toml

## Purpose

`pyproject.toml` defines the Python packaging metadata for the `pyynl` library and CLI tools. It makes the YNL Python implementation installable with setuptools and exposes console entry points.

## Important APIs and Data Structures

- `[build-system]` selects `setuptools.build_meta` with `setuptools>=61.0`.
- `[project]` names the package `pyynl`, sets version `0.0.1`, requires Python `>=3.9`, and declares runtime dependencies on `pyyaml==6.*` and `jsonschema==4.*`.
- `[tool.setuptools.packages.find]` limits discovered packages to `pyynl` and `pyynl.lib`.
- `[project.scripts]` installs `ynl = pyynl.cli:main` and `ynl-ethtool = pyynl.ethtool:main`.

## Control Flow

Python build frontends read this file, install build dependencies, discover the listed packages, install package dependencies, and generate executable wrappers that call the configured `main()` functions. The `ynl` wrapper enters the CLI in `pyynl/cli.py`.

## Dependencies

The packaging configuration depends on setuptools, PyYAML for YAML spec loading, and jsonschema for optional schema validation. The `ynl-ethtool` entry point depends on a `pyynl.ethtool` module that is not part of this work item's listed source files.

## Integration Points

This file is the bridge between the source tree and Python package installation. It controls what modules are importable after installation and how shell users reach the generic `ynl` command.

## Risks

The package discovery list is narrow; new subpackages would not be installed unless added. Dependency pins use major-version wildcards, so minor behavior changes in PyYAML or jsonschema can affect parsing and validation. The `ynl-ethtool` script must remain backed by an installed module, or package installation can produce a broken console script.

## Test and Build Signals

Build signals include `python -m build`, `pip install .`, or editable install completing successfully. Runtime signals include `ynl --help` invoking `pyynl.cli:main`, imports from `pyynl.lib` resolving, and schema validation paths finding compatible `pyyaml` and `jsonschema` versions.
