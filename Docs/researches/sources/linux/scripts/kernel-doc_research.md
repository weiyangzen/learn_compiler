# Research: sources/linux/scripts/kernel-doc

## Purpose
`kernel-doc` is the Python frontend for extracting formatted documentation comments from C source/header files.

## Important APIs/Data Structures
It defines `WERROR_RETURN_CODE`, command-line descriptions, `MsgFormatter`, and `main()`. Runtime work is delegated to `kdoc.kdoc_files.KernelFiles` and output formatters `RestFormat` and `ManFormat`. Arguments control verbosity, warning classes, output style, YAML generation, exported/internal filtering, symbol inclusion/exclusion, and input files.

## Control Flow
`main()` builds an argparse parser, normalizes warning options, configures logging, checks Python version before importing newer helper libraries, selects output mode, constructs `KernelFiles`, parses input and export files, prints generated messages, and exits with a warning-as-error code when requested.

## Dependencies
It depends on Python 3.6+ for full operation, local `scripts/lib/python/kdoc` modules, argparse/logging/os/sys, and the source files passed on the command line.

## Integration Points
Kernel documentation builds invoke this script to produce ReST, man, YAML, or warning-only output. `-export` and `-internal` integrate with `EXPORT_SYMBOL` scanning.

## Risks
The script intentionally avoids f-strings and delayed imports to fail gracefully on older Python during builds. CLI compatibility with the old Perl tool is important; option spelling changes can break documentation makefiles.

## Test/Build Signals
Signals include successful documentation generation, warning count behavior under `-Werror`, and build-time `--none` checks not breaking old Python environments.
