# Research: sources/linux/drivers/gpu/drm/xe/xe_gen_wa_oob.c

## Purpose
`xe_gen_wa_oob.c` is a host-side generator for out-of-band workaround rule tables. It reads a rule file and emits a generated C source fragment plus a generated header enum.

## Important APIs/data structures
The program entry point is `main()`. Important helpers are `print_usage()`, `print_parse_error()`, `strip()`, `parse()`, `xbasename()`, and `fn_to_prefix()`. Output templates are `HEADER` and `FOOTER`.

## Control flow
`main()` expects input rule, generated C source, and generated C header filenames, derives an uppercase prefix from the header basename, opens all files, writes the header preamble, calls `parse()`, writes the footer on success, and closes files. `parse()` skips blank/comment lines, rejects overlong lines, treats indented lines as continuations of the previous rule, emits enum entries for named rules, and emits `XE_RTP_NAME()`/`XE_RTP_RULES()` source entries with continuation rules joined by `OR`.

## Dependencies
It uses standard C library headers only: ctype, errno, stdbool, stdio, and string. Generated output references Xe RTP macros but this generator does not include their definitions.

## Integration points
The build system runs this tool to generate `generated/xe_wa_oob.h` and matching source consumed by workaround code such as EU-stall and GGTT OOB workaround checks.

## Risks
Argument validation checks `argc < 3` even though the usage requires three positional arguments plus program name; too-few arguments can access `argv[3]`. `strip()` assumes nonempty line length. Rule syntax errors stop generation with `-EINVAL`.

## Test/build signals
Build signals are successful execution during generated-source creation. Runtime signals for the tool are parse errors on invalid rules and generated enum/source files containing expected rule names and counts.
