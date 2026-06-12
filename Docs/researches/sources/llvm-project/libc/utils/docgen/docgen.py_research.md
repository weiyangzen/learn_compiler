# Research: sources/llvm-project/libc/utils/docgen/docgen.py

## Purpose
- Generates RST implementation-status documentation for libc headers from docgen YAML metadata.

## Important APIs/Data Structures
- `DocgenAPIFormatError` reports fatal schema problems.
- `check_api(header, api)` validates required metadata keys and warns about missing implementation roots.
- `load_api(header)` reads the YAML file.
- `print_functions_rst` and `print_macros_rst` emit RST list-tables.
- `get_choices` discovers YAML files and maps them to header-name CLI choices.
- `parse_args` defines the single `header_name` argument.

## Control Flow
- The script parses the selected header name, builds a `Header`, loads YAML, validates metadata, and prints header, macro, and function status tables to stdout.

## Dependencies
- Imports `yaml`, `argparse`, `pathlib`, and the local `Header` class from `header.py`.
- Relies on docgen YAML files living next to the script or below its directory tree.

## Integration Points
- Called as a command-line utility; generated RST is intended for libc documentation/status pages.

## Risks
- The docstring still mentions `posix-definition`, while validation accepts current keys such as `in-latest-posix` and removal markers.
- Choice generation only prefixes one parent directory level for nested YAML, which is a constraint for deeper header paths.

## Test/Build Signals
- Python definitions detected: DocgenAPIFormatError, check_api, load_api, print_tbl_dir, print_functions_rst, posix_basedefs_url, print_macros_rst, print_impl_status_rst, get_choices, parse_args; file length: 224 lines.
