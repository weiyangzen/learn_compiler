# Research: sources/linux/tools/net/ynl/pyynl/cli.py

## Purpose

`cli.py` implements the generic `ynl` command-line tool. It selects a YAML netlink spec, validates or documents it, executes do/dump/multi operations, queries kernel policy, subscribes to notifications, and formats output as pprint or JSON.

## Important APIs and Data Structures

- `Colors`, `color()`, and `term_width()` provide terminal-aware formatting for human-readable operation documentation.
- `schema_dir()` and `spec_dir()` locate in-tree or installed netlink schema/spec directories.
- `YnlEncoder` serializes bytes as hex and sets as sorted lists for JSON output.
- `print_attr_list()`, `print_mode_attrs()`, and `do_doc()` render message/operation attribute documentation from `SpecFamily`/`YnlFamily` metadata.
- `main()` owns all argparse setup and dispatches into `YnlFamily`, `SpecFamily`, `Netlink`, `NlError`, `SpecException`, and `YnlException`.

## Control Flow

`main()` builds grouped CLI options for family/spec selection, operations, input/output, notifications, flags, schema validation, and debug behavior. It can list available spec families directly from the spec directory. Otherwise it parses JSON request attributes, resolves either `--family` to a spec file or uses `--spec`, optionally validates the spec, constructs `YnlFamily`, and handles requested actions.

For execution, `--do` calls `ynl.do()`, `--dump` calls `ynl.dump()`, and repeated `--multi` entries are decoded from JSON and passed to `ynl.do_multi()`. `--policy` replaces execution with `ynl.get_policy()`. `--subscribe` joins a multicast group and `poll_ntf()` yields notifications until interrupted or duration expires. Output uses JSON when requested and pprint otherwise.

## Dependencies

The CLI depends on standard modules `argparse`, `json`, `os`, `pathlib`, `pprint`, `shutil`, `sys`, and `textwrap`. It appends its package directory to `sys.path` and imports `YnlFamily`, `Netlink`, `NlError`, `SpecFamily`, `SpecException`, and `YnlException` from the local `lib` package.

## Integration Points

`pyproject.toml` exposes this file as the `ynl` console script. The CLI integrates user-supplied JSON with the Python YNL runtime and spec parser. It also links installed specs under `/usr/share/ynl` or in-tree specs under the relative documentation directory.

## Risks

The tool assumes JSON input maps exactly to spec attribute names and lets runtime encoding raise on mismatches. Installed-spec mode disables schema validation by default and enables processing of unknown attributes, which changes strictness. `--dbg-small-recv` can deliberately force small receive buffers for diagnostics. The local `sys.path` append is practical for in-tree use but can affect import resolution.

## Test and Build Signals

CLI signals include `ynl --help`, `ynl --list-families`, `ynl --spec <file> --validate`, `ynl --spec <file> --list-ops`, and operation invocations returning decoded output. Error-path signals include `SpecException` causing exit status 1 during validation and `NlError` printing the kernel error before exiting.
