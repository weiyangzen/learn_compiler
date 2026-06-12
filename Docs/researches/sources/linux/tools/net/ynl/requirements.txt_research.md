# Research: sources/linux/tools/net/ynl/requirements.txt

## Purpose

`requirements.txt` pins the Python packages needed by YNL tooling and tests.

## Important APIs and Data Structures

The file contains two package constraints: `jsonschema==4.*` and `PyYAML==6.*`. These are package version selectors rather than code APIs.

## Control Flow

There is no runtime control flow. Python package installers read the file and install compatible package versions before running YNL scripts.

## Dependencies

`PyYAML` supports YAML parsing used by the C and RST generators. `jsonschema` supports schema validation in the broader YNL Python tooling invoked by CLI tests and generators.

## Integration Points

The file is consumed by developer or CI setup commands such as `pip install -r requirements.txt`. It supports `pyynl/ynl_gen_c.py`, `pyynl/ynl_gen_rst.py`, `tests/ethtool.py`, and CLI validation paths.

## Risks

The constraints allow any minor/patch release within major versions 4 and 6, so dependency behavior can still change. Too-strict major pins can also block newer compatible releases until this file is updated.

## Test and Build Signals

Useful signals are successful Python environment setup, successful imports of `yaml` and `jsonschema`, and passing YNL generator or CLI tests after installation.
