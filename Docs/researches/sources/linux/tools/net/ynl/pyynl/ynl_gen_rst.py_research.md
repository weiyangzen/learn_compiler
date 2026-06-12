# Research: sources/linux/tools/net/ynl/pyynl/ynl_gen_rst.py

## Purpose

`ynl_gen_rst.py` generates RST documentation from a netlink YAML specification. It is a thin command-line wrapper around the YNL documentation generator library.

## Important APIs and Data Structures

The script exposes `parse_arguments()`, `write_to_rstfile()`, and `main()`. It uses `argparse.Namespace` for parsed options and `YnlDocGenerator` for YAML-to-RST conversion. The main data value is the generated RST string returned by `parse_yaml_file()`.

## Control Flow

Argument parsing accepts `--verbose`, required `--output`, and optional `--input`. Verbose mode enables debug logging. Invalid input files and missing output paths terminate with `sys.exit(-1)`. `main()` constructs `YnlDocGenerator`, parses the selected YAML file, catches broad parser failures for a warning, and writes the returned RST content to the output path.

## Dependencies

The file depends on Python standard modules `os.path`, `pathlib`, `sys`, `argparse`, and `logging`. It adjusts `sys.path` to import `YnlDocGenerator` from the sibling `pyynl` library package.

## Integration Points

It integrates with the same YAML specs used by `ynl_gen_c.py`, but produces documentation rather than C artifacts. Generated output is expected to be consumed by kernel documentation build flows or manual documentation refreshes.

## Risks

The script overwrites an existing output file after only a debug log. It currently has a mutually exclusive group with only one input option, so future expansion must preserve argument semantics. Broad exception handling hides detailed stack traces unless verbose logging or manual debugging is used.

## Test and Build Signals

Good signals are successful invocation with `-i <spec> -o <rst>`, no invalid-file warning, non-empty RST output, and documentation builds accepting the generated file.
