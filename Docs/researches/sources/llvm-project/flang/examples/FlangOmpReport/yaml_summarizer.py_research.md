# Research: sources/llvm-project/flang/examples/FlangOmpReport/yaml_summarizer.py

## Purpose
This file combines per-file YAML output from `flang-omp-report` into either an aggregated OpenMP summary or a project-wide log.

## Important APIs/Data Structures
Important script entry points and helpers include:
- `find_yaml_files`
- `process_log`
- `add_clause`
- `process_summary`
- `clean_summary`
- `clean_log`
- `output_result`
- `process_yaml`
- `create_arg_parser`
- `parse_arguments`
- `main`

## Control Flow
The script parses command-line options, resolves search directories and glob patterns, loads each YAML document, dispatches to log or summary processing, optionally cleans empty clause lists, and writes either stdout or a requested output file.

## Dependencies
Dependencies include Python's standard library modules and third-party packages imported by the script:
- `sys`
- `glob`
- `argparse`
- `pathlib`
- `os.path`
- `ruamel.yaml`

## Integration Points
It integrates with the `flang-omp-report` plugin by consuming the YAML schema produced by the plugin: records with file, line, construct, and clause fields.

## Risks
It reads every matching YAML file without validating that the schema came from `flang-omp-report`, so unrelated YAML can fail or contaminate summaries.

## Test/Build Signals
Test signals are successful execution with `ruamel.yaml` installed, representative plugin YAML inputs, both summary and `--log` modes, recursive directory scans, and output-file writes.
